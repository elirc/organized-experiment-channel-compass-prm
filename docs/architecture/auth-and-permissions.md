# Auth And Permissions

## Session flow

Session is resolved in `src/lib/auth/session.ts` by `getRequestSession()` (`src/lib/auth/session.ts:13-29`). The function reads `x-demo-user-id`, falls back to `demo-channel-manager`, and then calls `userRepository.findSessionUserById()` in `src/repositories/userRepository.ts` so the request trusts a canonical user row instead of a raw header value.

```ts
const DEFAULT_DEMO_USER_ID = "demo-channel-manager";

export async function getRequestSession(request: Request): Promise<RequestSession> {
  const requestedUserId = request.headers.get("x-demo-user-id") ?? DEFAULT_DEMO_USER_ID;
  const user = await userRepository.findSessionUserById(requestedUserId);
```

What this does and does not protect:

- It **does** stop a caller from inventing a role: `role` and `partnerOrgId` come from the `User` row selected at `src/repositories/userRepository.ts:12-20`, never from the request.
- It **does not** authenticate anyone. Any caller who knows (or guesses) a seeded ID such as `demo-platform-admin` (`prisma/seed.ts:64`) becomes that user. Treat this as a local-demo switchboard only.
- A missing header is not an error: it silently becomes the channel manager. An unknown ID is a `401 UNAUTHORIZED` (`src/lib/auth/session.ts:17-19`).

Route-level auth is enforced in `src/lib/http/route-handlers.ts` inside `createAuthedRoute()` (`src/lib/http/route-handlers.ts:28-54`). That wrapper:

- calls `getRequestSession()` (`:34`)
- optionally calls `assertPermission()` from `src/lib/auth/permissions.ts` (`:36-38`)
- awaits the Next.js `params` (which may be a promise) before calling the handler (`:40`)
- catches **every** thrown value (`:42`) and passes it to `normalizeError()` in `src/lib/errors.ts:44-54`. `AppError` subclasses keep their status, a `ZodError` becomes `400 VALIDATION_ERROR` with `error.flatten()` as `details`, and **anything else** (including Prisma errors such as a unique-constraint violation) becomes a generic `500 INTERNAL_SERVER_ERROR`. Nothing is logged on that path, so the original error is lost.

(Correction: an earlier version of this page said the wrapper "catches `AppError` and `ZodError` failures". It catches everything; only those two keep a specific status.)

Because all API files use `createAuthedRoute()`, the auth edge stays centralized instead of spreading into every `route.ts`.

## Role model

The role list lives in `src/types/auth.ts` and is mapped to permissions in `src/lib/auth/permissions.ts` inside `rolePermissionMatrix`.

- `PLATFORM_ADMIN`
  Full access, including partner management and job processing.
- `CHANNEL_MANAGER`
  Internal channel operations: partner management, channel approval on deals, certification management, reporting.
- `SALES_REP`
  Internal sales operations: deal creation, sales approval, close outcomes, reporting.
- `FINANCE_MANAGER`
  Finance operations: MDF decisions, reimbursements, reporting, job processing.
- `PARTNER_ADMIN`
  Partner portal admin: read own partner data, create and submit deals, create MDF requests, read reports. Note that "read reports" is **not** limited to their own partner: the leaderboard is computed for all partners (see "Leaderboard visibility" below).
- `PARTNER_SELLER`
  Narrower partner seller: create and submit deals plus MDF creation, but no report access.

## Where authorization is enforced

### Route-level permission checks

- `src/app/api/partners/route.ts` calls `createAuthedRoute({ permission: "partner:manage" }, ...)` for partner onboarding.
- `src/app/api/jobs/process/route.ts` calls `createAuthedRoute({ permission: "jobs:process" }, ...)` for operator-only job processing.
- `src/app/api/mdf-requests/[requestId]/reimburse/route.ts` calls `createAuthedRoute({ permission: "mdf:reimburse" }, ...)` for finance-only reimbursement.

This catches obvious wrong-role access before the service layer runs.

### Service-level permission checks

Services still call `assertPermission()` even when the route already has a required permission. Examples:

- `src/services/partnerService.ts` calls `assertPermission(session, "partner:read")` in `listPartners()` and `assertPermission(session, "partner:manage")` in `createPartner()`.
- `src/services/dealRegistrationService.ts` calls `assertPermission(session, "deal:create")` in `createDeal()`.
- `src/services/mdfService.ts` calls `assertPermission(session, "mdf:read")` in `listRequests()`.

This duplication is deliberate. It keeps service functions safe if they are reused by another route, a job, or a future RPC boundary.

### Workflow-specific permission checks

Some permissions depend on the *current status* and the *next status*, not just the route:

- `src/domain/dealRegistration.ts` in `assertDealTransitionAllowed()` chooses between `deal:submit`, `deal:approve_sales`, `deal:approve_channel`, and `deal:close` based on the transition.
- `src/domain/mdfRequest.ts` in `assertMdfTransitionAllowed()` distinguishes submit, decide, and reimburse actions.

This is the important distinction between “who can call the endpoint” and “who can perform this exact transition right now.”

## Ownership and data isolation

Partner-visible queries are scoped by session-owned filters in `src/lib/auth/visibility.ts`.

- `buildPartnerVisibilityFilter()` is used by `src/repositories/partnerRepository.ts` so partner users only see their own `PartnerOrg`.
- `buildOwnedRecordVisibilityFilter()` is used by `src/repositories/dealRepository.ts` and `src/repositories/mdfRepository.ts` so partner users only see rows with their `partnerOrgId`.
- `assertPartnerOwnership()` is used in `src/services/dealRegistrationService.ts` and `src/services/mdfService.ts` before create flows, so a partner user cannot create records for another partner organization even if they tamper with the request body.

The practical rule is: **role checks decide capability, visibility filters decide data scope**. Both are required.

## Audit and async security-sensitive flows

- `src/lib/audit/auditLogger.ts` writes audit rows during service transactions.
- `src/services/dealRegistrationService.ts` writes `deal.transitioned` audit events (`:121-133`) and queues a `LEADERBOARD_REFRESH` job only when the new status is `APPROVED` (`:135-150`). Close, reject, and submit transitions enqueue nothing.
- `src/services/mdfService.ts` writes `mdf.decided` (`:109-121`) with **no** job, and in `reimburseRequest()` it enqueues the leaderboard job (`:155-168`) **before** writing `mdf.reimbursed` (`:170-182`). Order inside one transaction does not change the committed result, but the earlier claim here ("writes `mdf.decided` and `mdf.reimbursed` ... and only then enqueues") was wrong on both counts and has been corrected.

If these writes were moved outside the transaction, security reviews would have to reason about partially-applied workflow changes.

## Multi-tenancy decision

Full multi-tenancy is **not included**. The code is designed as a single vendor deployment with partner-owned data instead. That is realistic for a learning project because the most important architectural lessons here are explicit RBAC, ownership scoping, workflow transitions, and transactional side effects.

To add real multi-tenancy later without a rewrite:

1. Add `tenantId` to tenant-owned models in `prisma/schema.prisma`, at minimum `User`, `PartnerOrg`, `DealRegistration`, `MdfRequest`, `CertificationRecord`, `AuditLog`, `BackgroundJob`, and `LeaderboardSnapshot`.
2. Extend `RequestSession` in `src/types/auth.ts` and `getRequestSession()` in `src/lib/auth/session.ts` to carry `tenantId`.
3. Replace the current partner-only filters in `src/lib/auth/visibility.ts` with filters that always include `tenantId`, and then layer `partnerOrgId` constraints on top for partner users.
4. Update every repository method in `src/repositories/*.ts` that touches tenant-owned data so the Prisma `where` clauses include `tenantId`.
5. Update audit and job creation in `src/lib/audit/auditLogger.ts` and `src/repositories/backgroundJobRepository.ts` so async work is tenant-bound too.

If you skip step 4, you would have a codebase that *looks* tenant-aware in auth but still leaks data at the query layer.

## The full permission matrix (read from `src/lib/auth/permissions.ts:30-71`)

There are 15 permission strings (`src/lib/auth/permissions.ts:10-26`, counted, and asserted in the scratch test). `PLATFORM_ADMIN` gets `[...permissions]` (`:31`), i.e. all of them. "Y" means the role's array contains the permission.

| Permission | PLATFORM_ADMIN | CHANNEL_MANAGER | SALES_REP | FINANCE_MANAGER | PARTNER_ADMIN | PARTNER_SELLER |
| --- | --- | --- | --- | --- | --- | --- |
| `partner:read` | Y | Y | Y | Y | Y | Y |
| `partner:manage` | Y | Y | | | | |
| `deal:read` | Y | Y | Y | Y | Y | Y |
| `deal:create` | Y | Y | Y | | Y | Y |
| `deal:submit` | Y | | | | Y | Y |
| `deal:approve_sales` | Y | | Y | | | |
| `deal:approve_channel` | Y | Y | | | | |
| `deal:close` | Y | Y | Y | | | |
| `mdf:read` | Y | Y | Y | Y | Y | Y |
| `mdf:create` | Y | | | | Y | Y |
| `mdf:decide` | Y | | | Y | | |
| `mdf:reimburse` | Y | | | Y | | |
| `certification:manage` | Y | Y | | | | |
| `reports:view` | Y | Y | Y | Y | Y | |
| `jobs:process` | Y | | | Y | | |

Two consequences that are easy to miss when reading the matrix column by column:

1. **Internal users can create deals but cannot submit them.** `CHANNEL_MANAGER` and `SALES_REP` have `deal:create` but not `deal:submit`. A deal they create sits in `DRAFT` until a `PLATFORM_ADMIN` or a user of that partner submits it. The scratch test computed the submitters for `DRAFT -> SUBMITTED` as exactly `PLATFORM_ADMIN`, `PARTNER_ADMIN`, `PARTNER_SELLER`.
2. **Finance can read every deal.** `FINANCE_MANAGER` has `deal:read` and is internal (`isInternalRole`, `:88-90`), so `buildOwnedRecordVisibilityFilter()` returns `{}` and the deal list is unscoped.

## Who can perform each deal transition (computed, not guessed)

The scratch test fed every role through every legal edge of `allowedTransitions` (`src/domain/dealRegistration.ts:12-20`) using `assertDealTransitionAllowed()` copied verbatim. Result (11 tests passed overall; this table is test 1):

| Edge | Permission chosen at | Roles allowed |
| --- | --- | --- |
| `DRAFT -> SUBMITTED` | `:31-34` `deal:submit` | PLATFORM_ADMIN, PARTNER_ADMIN, PARTNER_SELLER |
| `SUBMITTED -> SALES_APPROVED` | `:36-39` `deal:approve_sales` | PLATFORM_ADMIN, SALES_REP |
| `SUBMITTED -> REJECTED` | `:46-50` `deal:approve_sales` | PLATFORM_ADMIN, SALES_REP |
| `SALES_APPROVED -> APPROVED` | `:41-44` `deal:approve_channel` | PLATFORM_ADMIN, CHANNEL_MANAGER |
| `SALES_APPROVED -> REJECTED` | `:46-50` `deal:approve_channel` | PLATFORM_ADMIN, CHANNEL_MANAGER |
| `APPROVED -> CLOSED_WON` / `CLOSED_LOST` | `:53` `deal:close` | PLATFORM_ADMIN, CHANNEL_MANAGER, SALES_REP |

The rejection rule is the subtle one. The permission depends on *where the deal currently is*:

```ts
  if (nextStatus === "REJECTED") {
    const permission = currentStatus === "SUBMITTED" ? "deal:approve_sales" : "deal:approve_channel";
    assertPermission(session, permission);
    return;
  }
```

Order matters too: the edge check (`:27-29`) runs before any permission check, so an illegal edge always produces `409 CONFLICT`, even for a role that would also have been forbidden. The scratch test asserts `PARTNER_SELLER` on `DRAFT -> APPROVED` gets `CONFLICT`, while `CHANNEL_MANAGER` on the legal `DRAFT -> SUBMITTED` gets `FORBIDDEN`.

## Visibility helpers, line by line

```ts
const NO_ACCESS_PARTNER_ORG_ID = "__no_access_partner__";

export function assertPartnerOwnership(session: RequestSession, partnerOrgId: string): void {
  if (!isInternalRole(session.role) && session.partnerOrgId !== partnerOrgId) {
    throw new ForbiddenError("Partner users can only act on their own organization.");
  }
}
```

(`src/lib/auth/visibility.ts:11-17`.) Then `buildPartnerVisibilityFilter()` (`:19-26`) returns `{}` for internal roles and `{ id: <partnerOrgId or sentinel> }` for partner roles; `buildOwnedRecordVisibilityFilter()` (`:28-35`) does the same with the key `partnerOrgId`. The two differ only in the column name because `PartnerOrg` is filtered on its own `id` while deals and MDF rows carry a foreign key.

Behaviour confirmed by the scratch test (test 6):

- internal role -> `{}` (no scoping), **even if** the internal user's row happens to have a `partnerOrgId`;
- partner role with `partner-acme` -> `{ partnerOrgId: "partner-acme" }`;
- partner role with `null` -> `{ partnerOrgId: "__no_access_partner__" }`, which matches no rows instead of matching all rows;
- `assertPartnerOwnership` for a partner of `partner-acme` acting on `partner-northstar` -> `FORBIDDEN`.

Where each helper is actually applied (grep for the function names):

| Helper | Call sites |
| --- | --- |
| `buildPartnerVisibilityFilter` | `src/repositories/partnerRepository.ts:31` (list), `:68` (by id) |
| `buildOwnedRecordVisibilityFilter` | `src/repositories/dealRepository.ts:48` (list), `:86` (by id); `src/repositories/mdfRepository.ts:46` (list), `:68` (by id) |
| `assertPartnerOwnership` | `src/services/dealRegistrationService.ts:46`; `src/services/mdfService.ts:49` |

Repositories that do **not** apply a visibility filter: `reportingRepository` (all partners, by design of the leaderboard), `backgroundJobRepository`, `auditLogRepository`, `certificationRepository.createRecord` (its caller checks via `partnerService.getPartner()` first), and `userRepository`.

## Leaderboard visibility (finding F8)

`GET /api/reports/leaderboard` requires `reports:view`, which `PARTNER_ADMIN` has (`src/lib/auth/permissions.ts:68`). The handler never passes the session to the service:

```ts
export const GET = createAuthedRoute({ permission: "reports:view" }, async ({ request }) => {
  const quarter = new URL(request.url).searchParams.get("quarter") ?? currentQuarterLabel(new Date());
  const leaderboard = await reportingService.getLeaderboard(quarter);
```

(`src/app/api/reports/leaderboard/route.ts:13-15`.) `reportingRepository.listPartnerMetricInputs()` has no `where` on `PartnerOrg` (`src/repositories/reportingRepository.ts:37-81`), so a partner admin receives every partner's `approvedDealArr` and `reimbursedMdf`. A ranked leaderboard shared among partners can be a legitimate product choice, but the dollar figures are competitively sensitive; this is a decision to make deliberately, not by omission. A narrower option: keep ranks and names for partner roles and drop the money columns.

## Stored-but-unenforced access fields (finding F11)

- `PartnerOrg.portalAccessEnabled` (`prisma/schema.prisma:90`) and `agreementStatus` (`:89`) are written at onboarding (`src/repositories/partnerRepository.ts:89-90`) but never read by `getRequestSession()` or any service. A partner whose portal access is disabled, or whose agreement is `EXPIRED`, can still log in (via header) and register deals.
- `DealRegistration.assignedSalesRepId` and `channelManagerId` are stored (`src/repositories/dealRepository.ts:111-112`) but the domain check only looks at the role. Any `SALES_REP` can sales-approve any deal, not just ones assigned to them.

## The default demo user and the UI (finding F1)

`apiFetch()` (`src/lib/query/apiClient.ts:7-23`) sets only `Content-Type`; no hook passes `x-demo-user-id`. So every request from the dashboard is made as `demo-channel-manager`. Cross-referencing the matrix:

| UI action | Permission needed | Result for CHANNEL_MANAGER |
| --- | --- | --- |
| Partners page "Create partner" | `partner:manage` | allowed |
| Deals page "Create draft deal" | `deal:create` | allowed (deal stays `DRAFT`) |
| Deal "Submit" | `deal:submit` | 403 |
| Deal "Sales approve" / reject from `SUBMITTED` | `deal:approve_sales` | 403 |
| Deal "Channel approve" / reject from `SALES_APPROVED`, close | `deal:approve_channel` / `deal:close` | allowed |
| MDF "Submit request" | `mdf:create` (route-level) | 403 |
| MDF "Approve" | `mdf:decide` | 403 |
| MDF "Reimburse" | `mdf:reimburse` | 403 |
| Reports page | `reports:view` | allowed |

A grep for `error` / `isError` in `src/app/(dashboard)` and `src/components` finds nothing, so these 403s are invisible in the UI: the button re-enables and nothing changes. To exercise partner or finance flows you must call the API with the header (for example from a REST client) or change the default ID.

## Debugging scenarios

1. **Symptom:** every request returns `401` "The supplied demo user could not be resolved."
   **Where to look:** `src/lib/auth/session.ts:15-19`, then the `User` table.
   **Cause:** the header names an ID that is not seeded, or the database was never seeded (`prisma/seed.ts` creates the seven demo users at `:61-109`).
2. **Symptom:** a partner admin gets `403 "Partner users can only act on their own organization."` creating a deal.
   **Where to look:** `src/services/dealRegistrationService.ts:46` -> `src/lib/auth/visibility.ts:13-17`.
   **Cause:** the body's `partnerOrgId` differs from the session's. The Deals page pre-fills `partner-acme` (`src/app/(dashboard)/deals/page.tsx:11`), so a Northstar admin hits this.
3. **Symptom:** a partner user gets `404` for a deal ID they can see in a database client.
   **Where to look:** `src/repositories/dealRepository.ts:82-87`.
   **Cause:** working as intended. The visibility filter is part of the `where`, so out-of-scope rows are indistinguishable from missing rows. This also avoids leaking existence.
4. **Symptom:** a `PARTNER_SELLER` gets `403` on the Reports page.
   **Where to look:** `src/lib/auth/permissions.ts:70`.
   **Cause:** `PARTNER_SELLER` has no `reports:view`; the wrapper rejects at `src/lib/http/route-handlers.ts:36-38`.
5. **Symptom:** an API call that should be a clean 409 comes back as 500 with "Unexpected server error."
   **Where to look:** `src/lib/errors.ts:44-54`.
   **Cause:** the thrown value was not an `AppError` or `ZodError`, typically a Prisma error (duplicate `slug`, unknown `definitionId` foreign key). Nothing logs it, so reproduce with a debugger or add logging in `normalizeError`.

## Exercises (junior -> senior)

1. **Goal:** list which roles can reject a deal that is `SALES_APPROVED`.
   **Check:** your answer is PLATFORM_ADMIN and CHANNEL_MANAGER, and you can point at `src/domain/dealRegistration.ts:47`.
2. **Goal:** explain why a partner user with a `null` `partnerOrgId` sees nothing instead of everything.
   **Check:** you cite the `??` sentinel at `src/lib/auth/visibility.ts:25` and `:34`, and explain what `{}` would have meant.
3. **Goal:** make the UI usable for more than one role without touching the server.
   **Check:** `apiFetch` sends `x-demo-user-id` from a role picker; Submit works as `demo-partner-admin-acme` and Sales approve as `demo-sales-rep`. (Not run here: needs deps and a database.)
4. **Goal:** enforce `portalAccessEnabled` for partner users.
   **Check:** `getRequestSession()` (or a helper it calls) rejects partner users whose org has portal access disabled, with a test that would fail on the current code. Decide whether that is `401` or `403` and justify it.
5. **Goal (senior):** decide and implement what partner roles may see on the leaderboard.
   **Check:** the service receives the session, partner roles get no other partner's dollar amounts, and a test pins the decision.

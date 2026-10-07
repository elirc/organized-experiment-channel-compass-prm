# Concepts Demonstrated

## Service layer
Where to look: `src/services/dealRegistrationService.ts` — `transitionDeal()` owns the transaction, workflow rule call, audit log write, and background job enqueue.
Also see: `src/services/mdfService.ts` for the same pattern applied to finance workflows.
Risk if wrong: Business logic leaks into routes or repositories, making it hard to review security and side effects.

## Repository pattern
Where to look: `src/repositories/dealRepository.ts` — `findVisibleById()` and `updateStatus()` contain Prisma-specific query logic but do not decide whether a transition is valid.
Also see: `src/repositories/reportingRepository.ts` for reporting-oriented query composition.
Risk if wrong: Query shapes and scoping rules get duplicated across services and eventually diverge.

## Zod validation boundary
Where to look: `src/lib/validation/dealSchemas.ts` — `dealTransitionSchema` validates the route payload before the service layer sees it.
Also see: `src/app/api/deals/[dealId]/transition/route.ts` for the exact `parse()` call site.
Risk if wrong: Invalid shapes reach the service layer and produce inconsistent errors or corrupt state.

## Auth/session flow
Where to look: `src/lib/auth/session.ts` — `getRequestSession()` turns a request into a canonical `RequestSession`.
Also see: `src/lib/http/route-handlers.ts` for the wrapper that makes all routes use this flow.
Risk if wrong: Routes trust unverified request data or different endpoints build sessions differently.

## Role-based access control
Where to look: `src/lib/auth/permissions.ts` — `rolePermissionMatrix`, `hasPermission()`, and `assertPermission()` define the RBAC contract.
Also see: `src/app/api/jobs/process/route.ts` for a route that relies on `jobs:process`.
Risk if wrong: A role change quietly expands or shrinks access across the entire app.

## Ownership-scoped data access
Where to look: `src/lib/auth/visibility.ts` — `buildOwnedRecordVisibilityFilter()` and `assertPartnerOwnership()` enforce partner-specific boundaries.
Also see: `src/repositories/mdfRepository.ts` and `src/repositories/dealRepository.ts`, where those filters are applied to Prisma queries.
Risk if wrong: Partner users can view or create records for another partner account.

## Status and state transitions
Where to look: `src/domain/dealRegistration.ts` — `assertDealTransitionAllowed()` is the deal state machine.
Also see: `src/domain/mdfRequest.ts` for the MDF version.
Risk if wrong: Workflows become bypassable and approval history loses meaning.

## Audit logging
Where to look: `src/lib/audit/auditLogger.ts` — `recordAuditEvent()` writes structured audit rows during service transactions.
Also see: `src/services/partnerService.ts`, `src/services/dealRegistrationService.ts`, and `src/services/mdfService.ts` for concrete audit call sites.
Risk if wrong: Security reviews and incident response lose the ability to reconstruct what happened.

## Background job design
Where to look: `src/services/backgroundJobService.ts` — `processDueJobs()` owns job lifecycle transitions and dispatch.
Also see: `src/repositories/backgroundJobRepository.ts` for the persisted job state and `src/app/api/jobs/process/route.ts` for the operator entry point.
Risk if wrong: Async work is duplicated, lost, or impossible to debug.

## Reporting snapshot pattern
Where to look: `src/services/reportingService.ts` — `getLeaderboard()` reads snapshots first and falls back to live computation, while `refreshLeaderboardSnapshot()` persists derived rows.
Also see: `src/repositories/reportingRepository.ts` for the quarter-bounded metric input query.
Risk if wrong: Reports become either too expensive to run live or too stale to trust.

## Transaction boundary discipline
Where to look: `src/services/dealRegistrationService.ts` — the `db.$transaction()` block in `transitionDeal()` wraps the status update, approval insert, audit log write, and job enqueue.
Also see: `src/services/mdfService.ts` for the reimbursement transaction.
Risk if wrong: Partial writes leave the system in impossible states that are hard to repair manually.

## Future tenantization
Where to look: `docs/architecture/auth-and-permissions.md` — the “Multi-tenancy decision” section explains how `tenantId` would need to flow through `prisma/schema.prisma`, `src/types/auth.ts`, `src/lib/auth/session.ts`, and `src/lib/auth/visibility.ts`.
Also see: `src/repositories/*.ts`, which would all need tenant-aware `where` clauses.
Risk if wrong: A later multi-tenant retrofit would look complete at the auth layer but still leak data in repository queries.

---

# The same concepts, in the code

The list above says *where* each concept lives. This half shows the actual lines (copied exactly), what the code gets right, where it falls short, and a Goal/Check for each. Snippets that were exercised by the dependency-free scratch test are marked "ran"; everything else was verified by reading only.

## Passing the transaction through: `DbExecutor`

```ts
export const db = global.__prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") {
  global.__prisma = db;
}

export type DbExecutor = PrismaClient | Prisma.TransactionClient;
```

(`src/lib/db.ts:8-14`.) Two ideas in seven lines. First, the `global.__prisma` cache prevents Next.js dev hot-reloads from opening a new connection pool on every edit. Second, `DbExecutor` lets every repository method accept either the root client or a transaction client, with the root client as the default:

```ts
  async create(input: AuditInput, executor: DbExecutor = db) {
```

(`src/repositories/auditLogRepository.ts:20`.) That default is what makes the transaction discipline *opt-in*: a service that forgets to pass `tx` still compiles and silently writes outside the transaction.

**Goal:** check every write inside a `db.$transaction` callback passes `tx`. **Check:** in `src/services/*.ts`, each repository call and `recordAuditEvent` inside a transaction ends with `tx` (`partnerService.ts:45,59`; `certificationService.ts:43,57`; `dealRegistrationService.ts:68,83,106,117,132,148`; `mdfService.ts:68,82,106,120,141,152,167,181`). Verified by reading; all pass `tx`.

## Two layers of authorization

Capability is the role matrix; scope is the query filter. In a single service method you see both:

```ts
  async createDeal(session: RequestSession, input: CreateDealInput) {
    assertPermission(session, "deal:create");
    assertPartnerOwnership(session, input.partnerOrgId);

    const partner = await partnerRepository.findVisibleById(session, input.partnerOrgId);
```

(`src/services/dealRegistrationService.ts:44-48`.) The first line asks "may this role create deals at all?", the second "for this partner?", and the third re-checks via the database that the partner exists *and* is visible. **Ran:** the scratch test confirmed `assertPartnerOwnership` rejects an Acme partner admin acting on Northstar and lets an internal role act on any partner.

**Goal:** explain why the third line is still needed after the second. **Check:** for internal users `assertPartnerOwnership` is a no-op (`src/lib/auth/visibility.ts:14`), so only the lookup catches a non-existent `partnerOrgId` and turns it into a 404 instead of a foreign-key 500.

## State machines as data

```ts
  if (!allowedTransitions[currentStatus].includes(nextStatus)) {
    throw new ConflictError(`Cannot move a deal from ${currentStatus} to ${nextStatus}.`);
  }
```

(`src/domain/dealRegistration.ts:27-29`.) The table of edges is data; the function is a lookup. Self-transitions (`APPROVED -> APPROVED`) and moves out of terminal states are rejected without special cases. **Ran:** test 2 asserts `CLOSED_WON -> CLOSED_WON` is a 409 even for `PLATFORM_ADMIN`.

Where it falls short: the table is only consulted with a status read *before* the transaction, so it guarantees legal edges for one request at a time, not under concurrency (finding F3, `docs/architecture/request-lifecycle.md`).

**Goal:** add a `CLOSED_WON -> APPROVED` "reopen" edge. **Check:** you change one array at `src/domain/dealRegistration.ts:18`, decide which permission it needs, and notice that `src/components/deals/DealBoard.tsx:1-18` must change separately because the UI keeps its own copy of the edges.

## Conditional validation with `.refine`

```ts
  .refine(
    (input) => (input.nextStatus === "REJECTED" ? Boolean(input.rejectionReason?.trim()) : true),
    {
      message: "A rejection reason is required when rejecting a deal.",
      path: ["rejectionReason"],
    },
  );
```

(`src/lib/validation/dealSchemas.ts:31-37`.) The `path` puts the error under `fieldErrors.rejectionReason` in `error.flatten()`, which is what `normalizeError` returns as `details` (`src/lib/errors.ts:50`). The `.trim()` means a whitespace-only reason fails. Not run: needs `zod`.

Where it falls short: the same pattern is not applied to date pairs (`plannedStartDate`/`plannedEndDate`, `achievedAt`/`expiresAt`, `agreementEffectiveDate`/`agreementRenewalDate`).

**Goal:** add a refine to `createMdfRequestSchema` so the end date cannot precede the start. **Check:** the error lands at `fieldErrors.plannedEndDate`.

## One source of truth for enum values (mostly)

```ts
export const dealStatuses = [
  "DRAFT",
  "SUBMITTED",
  "SALES_APPROVED",
  "APPROVED",
  "REJECTED",
  "CLOSED_WON",
  "CLOSED_LOST",
] as const;
export type DealStatus = (typeof dealStatuses)[number];
```

(`src/types/domain.ts:10-19`.) The `as const` array gives both a runtime list (for `z.enum(dealStatuses)` at `src/lib/validation/dealSchemas.ts:22,27`) and a compile-time union. The MDF schema does **not** follow this: `listMdfRequestsQuerySchema` spells the five statuses out as a literal array (`src/lib/validation/mdfSchemas.ts:18`) even though `mdfRequestStatuses` exists (`src/types/domain.ts:21-27`). The values match today, but the duplication is a drift risk. The Prisma enums in `prisma/schema.prisma:10-64` are a third copy.

**Goal:** remove one copy. **Check:** `mdfSchemas.ts` imports `mdfRequestStatuses` and the literal array is gone.

## Sentinel values instead of empty filters

```ts
  return { partnerOrgId: session.partnerOrgId ?? NO_ACCESS_PARTNER_ORG_ID };
```

(`src/lib/auth/visibility.ts:34`.) If a partner user's `partnerOrgId` were `null`, `{ partnerOrgId: null }` would match rows with a null foreign key (none exist, since the column is required) and `{}` would match *everything*. The sentinel makes the failure mode "see nothing". **Ran:** test 6.

**Goal:** name the other place this file uses the same trick. **Check:** `buildPartnerVisibilityFilter`, `src/lib/auth/visibility.ts:25`.

## Idempotent derived data

```ts
    return executor.leaderboardSnapshot.upsert({
      where: {
        quarter_partnerOrgId: {
          quarter: input.quarter,
          partnerOrgId: input.partnerOrgId,
        },
      },
```

(`src/repositories/reportingRepository.ts:84-90`.) Upserting on the compound unique key means re-running a refresh overwrites rather than duplicates. That is why the double-processing risk in the job runner (finding F9) is mostly harmless today.

Where it falls short: the upserts run with `Promise.all` and no transaction (`src/services/reportingService.ts:94-108`), so a failure midway leaves some partners refreshed and others stale, while the job is marked `FAILED`.

**Goal:** make a refresh all-or-nothing. **Check:** the upserts run inside `db.$transaction` with the `tx` passed as the `executor` argument the repository already accepts.

## Time windows: UTC and exclusive ends

```ts
  const startMonth = (quarter - 1) * 3;
  const start = new Date(Date.UTC(year, startMonth, 1, 0, 0, 0));
  const end = new Date(Date.UTC(year, startMonth + 3, 1, 0, 0, 0));
```

(`src/lib/time.ts:18-20`.) The query uses `gte: start, lt: end` (`src/repositories/reportingRepository.ts:44-45`, `:58-59`), so an event at exactly midnight on the first day of the next quarter belongs to the next quarter, and there is no `23:59:59.999` arithmetic. **Ran:** test 7 checks `2026-Q4` spans `2026-10-01` to `2027-01-01` and that `2026-03-31T23:59:59Z` is Q1.

Where it falls short: the input is never validated (finding F7, also ran).

**Goal:** explain why `Date.UTC(year, 12, 1)` is not an error. **Check:** JavaScript normalises month 12 to January of the next year, which is exactly how `2026-Q4` gets its end bound and also how `2026-Q5` silently becomes 2027 Q1.

## Snapshot-or-live reads

```ts
    const snapshots = await reportingRepository.listLeaderboardSnapshots(quarter);

    if (snapshots.length > 0) {
```

(`src/services/reportingService.ts:64-66`.) The design keeps the page useful before the first job runs. The weakness is the cache-invalidation story: snapshots never expire and only two events enqueue a refresh (deal approval, MDF reimbursement). See finding F6.

**Goal:** list three writes that change the live score but do not refresh the snapshot. **Check:** recording a certification, closing an approved deal, onboarding a partner.

## Job lifecycle with per-item results

```ts
    for (const job of jobs) {
      await backgroundJobRepository.markRunning(job.id);
```

(`src/services/backgroundJobService.ts:16-17`.) Jobs go `QUEUED -> RUNNING -> SUCCEEDED|FAILED`, and the endpoint returns one result per job. Where it falls short: claiming is a read followed by an unconditional update (`src/repositories/backgroundJobRepository.ts:24-47`), so two concurrent runners can claim the same job; and nothing retries `FAILED` jobs or rescues stuck `RUNNING` ones.

**Goal:** make claiming safe for two runners. **Check:** the claim is an `updateMany({ where: { id, status: "QUEUED" } })` whose `count` decides whether this runner owns the job.

## Client cache invalidation

```ts
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["deals"] });
      queryClient.invalidateQueries({ queryKey: ["leaderboard"] });
    },
```

(`src/hooks/useDeals.ts:48-51`.) Invalidating by key prefix `["leaderboard"]` refetches every cached quarter. The query client sets `staleTime: 30_000` and disables refetch-on-focus (`src/lib/query/queryClient.ts:6-9`), so without these invalidations the UI could show 30-second-old data after a mutation.

**Goal:** decide whether `useMdfRequests.decideRequest` should also invalidate the leaderboard. **Check:** no, because approval alone does not change any scored metric (only reimbursement does), which matches `src/hooks/useMdfRequests.ts:48-50`.

## Error normalisation at one edge

```ts
export function normalizeError(error: unknown): AppError {
  if (error instanceof AppError) {
    return error;
  }

  if (error instanceof ZodError) {
    return new ValidationAppError("Request validation failed.", error.flatten());
  }

  return new AppError("Unexpected server error.", 500, "INTERNAL_SERVER_ERROR");
}
```

(`src/lib/errors.ts:44-54`.) The good part: one response shape for every route, and no stack traces leak. The gap: the final branch throws away the original error without logging it, and maps known database conditions (unique, foreign key) to 500.

**Goal:** map Prisma's unique-violation code to 409. **Check:** a branch for Prisma's known-request error with code `P2002` returns `ConflictError`, and the original error is logged in the 500 branch. Not run: needs `@prisma/client`.

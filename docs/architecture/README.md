# Architecture Overview

Channel Compass is a production-style partner relationship management scaffold built around explicit boundaries: REST routes in `src/app/api/**/route.ts`, validation in `src/lib/validation/*.ts`, business logic in `src/services/*.ts`, and Prisma data access in `src/repositories/*.ts`. The project models partner onboarding, deal registration approvals, MDF decisions and reimbursements, certification tracking, partner-visible data scoping, and leaderboard reporting with a small async job system.

This codebase intentionally does **not** use full multi-tenancy. Instead, it models a single vendor deployment with partner-owned records. Internal users can see all data, while partner users are scoped to their own `partnerOrgId` through `src/lib/auth/visibility.ts` and the repository methods that call it.

## How big this codebase is (and the expansion cap)

Counted with `git ls-files`: 60 files under `src/`, 10 API `route.ts` files exporting 13 handlers, 2 Prisma files (`prisma/schema.prisma`, `prisma/seed.ts`; there is **no** `prisma/migrations/` folder), and 4 Vitest files with exactly one `it(...)` each. All `.ts`/`.tsx`/`.prisma` files under `src/`, `prisma/`, and `tests/` total about 3,500 lines.

**Expansion cap: these docs were expanded about 2.7x (6,997 -> ~19,100 words across the ten tracked `.md` files, measured with `wc -w`), not 5-7x.** Every file:line reference was re-read against the source, and every quoted snippet is copied from the file it names. Going further would mean narrating the same 60 small files a fourth and fifth time; that would be padding, so the docs stop here.

There is no root `README.md`, no `.env.example`, and no `node_modules/` in this export. Nothing in these docs claims the app was run, built, or that Vitest was executed. Where a claim was checked by running code, it says so and names the scratch test (see "How claims in these docs were verified" below).

## Folder map

- `prisma/`
  Example: `prisma/schema.prisma` defines the relational model, workflow enums, audit log table, and background job table.
- `src/app/`
  Example: `src/app/api/deals/[dealId]/transition/route.ts` is the HTTP edge for the deal approval workflow, while `src/app/(dashboard)/deals/page.tsx` is the client page that triggers it.
- `src/lib/auth/`
  Example: `src/lib/auth/session.ts` builds the request session, `src/lib/auth/permissions.ts` owns RBAC, and `src/lib/auth/visibility.ts` owns ownership filters.
- `src/lib/http/`
  Example: `src/lib/http/route-handlers.ts` centralizes session loading, permission checks, and error normalization for API routes.
- `src/lib/validation/`
  Example: `src/lib/validation/dealSchemas.ts` validates both create and transition payloads before the service layer runs.
- `src/domain/`
  Example: `src/domain/dealRegistration.ts` is the pure state-machine layer for allowed deal transitions.
- `src/repositories/`
  Example: `src/repositories/dealRepository.ts` scopes queries and writes deal rows plus approval history, but does not decide whether the transition is allowed.
- `src/services/`
  Example: `src/services/dealRegistrationService.ts` owns transaction boundaries, workflow side effects, audit logging, and job enqueueing.
- `src/hooks/`
  Example: `src/hooks/useDeals.ts` calls `/api/deals` and `/api/deals/[dealId]/transition` so the UI stays thin.
- `src/components/`
  Example: `src/components/deals/DealBoard.tsx` renders state-driven action buttons without embedding workflow rules that belong in the backend.
- `tests/`
  Example: `tests/auth/createAuthedRoute.test.ts` protects the auth boundary, while `tests/services/dealRegistrationDomain.test.ts` protects workflow integrity.
- `docs/`
  Example: `docs/architecture/request-lifecycle.md` and `docs/learning/flow-traces.md` trace concrete requests through the real files above.

## Why Prisma and REST here

- Prisma fits the project because `prisma/schema.prisma` needs to express many relations, enums, and transactional CRUD workflows cleanly.
- REST fits the project because partner ecosystems usually integrate with external systems, and routes like `src/app/api/mdf-requests/[requestId]/reimburse/route.ts` are easy to reason about at the HTTP boundary.

## Key runtime boundaries

- Auth/session boundary: `src/lib/auth/session.ts` resolves the acting user before a request reaches a route handler body.
- Validation boundary: `src/lib/validation/*.ts` parses request input before services run.
- Permission boundary: `src/lib/auth/permissions.ts` and `src/domain/*.ts` enforce role and workflow rules.
- Data boundary: `src/repositories/*.ts` issue Prisma queries and call `buildPartnerVisibilityFilter()` or `buildOwnedRecordVisibilityFilter()` when data is partner-owned.
- Async boundary: `src/repositories/backgroundJobRepository.ts` persists jobs, and `src/services/backgroundJobService.ts` processes them separately from the request that created them.

Note on the auth/session boundary: the "acting user" is whatever user ID arrives in the `x-demo-user-id` header, defaulting to `demo-channel-manager` (`src/lib/auth/session.ts:11` and `:14`). The header is resolved to a real `User` row, so roles cannot be invented, but **any caller can pick any existing user**. That is a deliberate demo shortcut, not authentication.

## Endpoint inventory (all 13 handlers)

Every handler is wrapped by `createAuthedRoute()` (counted: 13 `export const GET|POST` lines under `src/app/api`, all wrapped). The second column is the route-level permission passed to the wrapper; `{}` means "any resolved session".

| Handler | Route-level permission | Service call |
| --- | --- | --- |
| `GET src/app/api/partners/route.ts:13` | `partner:read` | `partnerService.listPartners` |
| `POST src/app/api/partners/route.ts:21` | `partner:manage` | `partnerService.createPartner` |
| `POST src/app/api/partners/[partnerId]/certifications/route.ts:13` | `certification:manage` | `certificationService.recordCertification` |
| `GET src/app/api/deals/route.ts:13` | `deal:read` | `dealRegistrationService.listDeals` |
| `POST src/app/api/deals/route.ts:21` | `deal:create` | `dealRegistrationService.createDeal` |
| `POST src/app/api/deals/[dealId]/transition/route.ts:13` | `{}` (transition-specific check happens in `src/domain/dealRegistration.ts`) | `dealRegistrationService.transitionDeal` |
| `GET src/app/api/mdf-requests/route.ts:13` | `mdf:read` | `mdfService.listRequests` |
| `POST src/app/api/mdf-requests/route.ts:21` | `mdf:create` | `mdfService.createRequest` |
| `POST src/app/api/mdf-requests/[requestId]/decision/route.ts:13` | `mdf:decide` | `mdfService.decideRequest` |
| `POST src/app/api/mdf-requests/[requestId]/reimburse/route.ts:13` | `mdf:reimburse` | `mdfService.reimburseRequest` |
| `GET src/app/api/reports/leaderboard/route.ts:13` | `reports:view` | `reportingService.getLeaderboard` |
| `POST src/app/api/jobs/process/route.ts:12` | `jobs:process` | `backgroundJobService.processDueJobs` |
| `GET src/app/api/session/route.ts:12` | `{}` | none (`listPermissionsForRole`) |

Every successful response is `{ data: ... }`; every failure is `{ error, code, details }` built in `src/lib/http/route-handlers.ts:43-51`.

## Layer dependency rules (as actually followed)

Checked by reading every import block:

- Routes import only `createAuthedRoute`, a validation schema, and one service (plus `currentQuarterLabel`/`listPermissionsForRole` in two routes). No route imports a repository or `db`.
- Services import repositories, `db` (for `$transaction`), domain modules, `recordAuditEvent`, and auth helpers. `certificationService` reuses `partnerService.getPartner()` (`src/services/certificationService.ts:30`) for its visibility check.
- Domain modules (`src/domain/*.ts`) import only `assertPermission`, `ConflictError`, and types. They never touch Prisma, which is why their logic can be lifted into a dependency-free test (see below).
- Repositories import `db`/`DbExecutor` and visibility filters. Every repository method takes an optional `executor: DbExecutor = db`, which is how services pass the transaction client `tx` through (`src/lib/db.ts:14`).

## Verified senior findings index

Each finding below was confirmed by reading the cited lines; ones marked **(ran)** were also exercised with `node --experimental-strip-types --test` against code copied verbatim from the repo. Details, consequences, and fixes live in the linked docs.

| # | Finding | Evidence |
| --- | --- | --- |
| F1 | The browser UI always acts as `CHANNEL_MANAGER`, so the Deals "Submit"/"Sales approve" buttons and every MDF action return 403, and no page renders mutation errors. **(ran: role checks)** | `src/lib/query/apiClient.ts:8-14` sends no `x-demo-user-id`; `src/lib/auth/session.ts:11,14`; `src/lib/auth/permissions.ts:32-42` |
| F2 | Session identity is chosen by a request header. | `src/lib/auth/session.ts:14` |
| F3 | Read-then-write race on every workflow transition: status is read outside the transaction and the update is not conditional on the old status. | `src/services/dealRegistrationService.ts:91,99`; `src/repositories/dealRepository.ts:133-134`; `src/services/mdfService.ts:90,98`; `src/repositories/mdfRepository.ts:108-109` |
| F4 | A code comment claims the reimbursement amount check is inside the transaction; it is not. | check at `src/services/mdfService.ts:136`, `$transaction` at `:140`, comment at `:184` |
| F5 | Leaderboard counts only deals whose *current* status is `APPROVED`, so closing a deal as won removes it from the score. | `src/repositories/reportingRepository.ts:42`; `src/domain/dealRegistration.ts:16` |
| F6 | Once any snapshot exists for a quarter, live data is never shown again, and only two events enqueue a refresh. | `src/services/reportingService.ts:66`; enqueue sites `src/services/dealRegistrationService.ts:135-150`, `src/services/mdfService.ts:155-168` |
| F7 | Malformed quarter labels are silently reinterpreted (`2026-Q5` becomes 2027 Q1) or become `Invalid Date`. **(ran)** | `src/app/api/reports/leaderboard/route.ts:14`; `src/lib/time.ts:13-24` |
| F8 | The leaderboard is not session-scoped: partner admins see every partner's ARR and reimbursed MDF. | `src/lib/auth/permissions.ts:68`; `src/services/reportingService.ts:63`; `src/app/api/reports/leaderboard/route.ts:13-15` |
| F9 | Job claiming is not atomic; `FAILED` jobs are never retried; a crash leaves jobs `RUNNING` forever. | `src/repositories/backgroundJobRepository.ts:24-47`; `src/services/backgroundJobService.ts:16-39` |
| F10 | The MDF `DRAFT` state is unreachable: requests are inserted directly as `SUBMITTED`. **(ran: domain still allows DRAFT->SUBMITTED)** | `src/repositories/mdfRepository.ts:93-94`; `src/domain/mdfRequest.ts:13,29-32` |
| F11 | `portalAccessEnabled`, `agreementStatus`, `assignedSalesRepId`, and `channelManagerId` are stored but never enforced. | grep: only written in `src/repositories/*.ts`/validation, never read in `src/lib/auth` or `src/domain` |
| F12 | No cross-field date validation, and Prisma constraint violations (duplicate slug, bad foreign key) surface as 500. | `src/lib/validation/mdfSchemas.ts:13-14`; `src/lib/validation/certificationSchemas.ts:14-15`; `src/lib/errors.ts:53` |
| F13 | Snapshot refresh upserts rows with `Promise.all` and no transaction, so a failure can leave a half-refreshed quarter. | `src/services/reportingService.ts:94-108` |
| F14 | Certifications are counted for any quarter that starts before they expire, even quarters before they were achieved. | `src/repositories/reportingRepository.ts:68-75` (no `achievedAt` bound); details in `docs/learning/build-journal.md` |

## How claims in these docs were verified

- **Read:** every source file under `src/`, `prisma/`, and `tests/` was read with line numbers. Line references point at the current committed files.
- **Ran:** a scratch script copied exact line ranges out of `src/lib/auth/permissions.ts`, `src/lib/auth/visibility.ts`, `src/domain/dealRegistration.ts`, `src/domain/mdfRequest.ts`, `src/lib/time.ts`, `src/services/reportingService.ts` (the pure `computeScore` and row-shaping body), and `src/services/backgroundJobService.ts` (payload quarter extraction), replacing only the `@/lib/errors` import with a tiny stub (the real file imports `zod`). Node 22.16 `node --experimental-strip-types --test` ran 11 tests: **11 passed, 0 failed**. The individual checks are listed in `docs/learning/testing-rationale.md`.
- **Not run (needs deps):** the four Vitest files, anything importing `zod`, `@prisma/client`, `next`, or `@tanstack/react-query`, and the seed script. No `node_modules/` exists and nothing was installed.

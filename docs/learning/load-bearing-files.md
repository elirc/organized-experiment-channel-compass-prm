# Load-Bearing Files

## `src/lib/http/route-handlers.ts`
- What it does: Centralizes session loading, optional permission checks, and error-to-response mapping in `createAuthedRoute()`.
- What calls it: All API route files in `src/app/api/**/route.ts`.
- What it calls: `src/lib/auth/session.ts`, `src/lib/auth/permissions.ts`, and `src/lib/errors.ts`.
- What would break or become insecure if this file were wrong: Routes could drift into inconsistent auth behavior or leak raw exceptions instead of controlled error shapes.
- What a junior engineer would likely miswrite here: Wrapping some routes but not others, which creates accidental unauthenticated edges.

## `src/lib/auth/permissions.ts`
- What it does: Owns the RBAC matrix and the `assertPermission()` helper.
- What calls it: `src/lib/http/route-handlers.ts`, `src/services/*.ts`, and `src/domain/*.ts`.
- What it calls: `src/lib/errors.ts`.
- What would break or become insecure if this file were wrong: Roles would gain or lose capabilities silently across the whole product.
- What a junior engineer would likely miswrite here: Using roles as permissions directly instead of introducing a separate permission layer.

## `src/lib/auth/visibility.ts`
- What it does: Converts a session into partner-scoped query filters and partner ownership guards.
- What calls it: `src/repositories/partnerRepository.ts`, `src/repositories/dealRepository.ts`, `src/repositories/mdfRepository.ts`, `src/services/dealRegistrationService.ts`, and `src/services/mdfService.ts`.
- What it calls: `src/lib/auth/permissions.ts` and `src/lib/errors.ts`.
- What would break or become insecure if this file were wrong: Partner users could read or create records for another partner organization.
- What a junior engineer would likely miswrite here: Returning an empty filter for malformed partner sessions and turning a bad session into full-table access.

## `src/domain/dealRegistration.ts`
- What it does: Defines allowed deal status transitions in `allowedTransitions` and enforces them in `assertDealTransitionAllowed()`.
- What calls it: `src/services/dealRegistrationService.ts`.
- What it calls: `src/lib/auth/permissions.ts` and `src/lib/errors.ts`.
- What would break or become insecure if this file were wrong: Deals could bypass sales/channel approval or be closed from invalid states.
- What a junior engineer would likely miswrite here: Checking only the destination state without considering the current one.

## `src/services/dealRegistrationService.ts`
- What it does: Owns deal creation, transition logic, transactions, approval history, audit logging, and leaderboard refresh enqueueing.
- What calls it: `src/app/api/deals/route.ts` and `src/app/api/deals/[dealId]/transition/route.ts`.
- What it calls: `src/domain/dealRegistration.ts`, `src/repositories/dealRepository.ts`, `src/repositories/partnerRepository.ts`, `src/repositories/backgroundJobRepository.ts`, and `src/lib/audit/auditLogger.ts`.
- What would break or become insecure if this file were wrong: Deal workflow history would become inconsistent, approvals could skip required stages, and downstream reporting jobs would miss key changes.
- What a junior engineer would likely miswrite here: Performing the status update and the approval-history insert in separate non-transactional steps.

## `src/services/mdfService.ts`
- What it does: Owns MDF submission, finance decisioning, reimbursement, audit logging, and leaderboard side effects.
- What calls it: `src/app/api/mdf-requests/route.ts`, `src/app/api/mdf-requests/[requestId]/decision/route.ts`, and `src/app/api/mdf-requests/[requestId]/reimburse/route.ts`.
- What it calls: `src/domain/mdfRequest.ts`, `src/repositories/mdfRepository.ts`, `src/repositories/partnerRepository.ts`, `src/repositories/backgroundJobRepository.ts`, and `src/lib/audit/auditLogger.ts`.
- What would break or become insecure if this file were wrong: Finance could over-reimburse requests or create payout records without a valid approval chain.
- What a junior engineer would likely miswrite here: Trusting the client-provided approved amount instead of reloading the server-side request.

## `src/repositories/reportingRepository.ts`
- What it does: Loads quarter-bounded reporting inputs and persists leaderboard snapshots.
- What calls it: `src/services/reportingService.ts`.
- What it calls: `src/lib/db.ts`.
- What would break or become insecure if this file were wrong: Reports would miscount deal ARR or MDF reimbursements and quietly show the wrong leaderboard.
- What a junior engineer would likely miswrite here: Forgetting to bound one side of the time window, especially for reimbursements.

## `src/services/backgroundJobService.ts`
- What it does: Processes queued jobs and dispatches them to reporting refresh logic.
- What calls it: `src/app/api/jobs/process/route.ts`.
- What it calls: `src/repositories/backgroundJobRepository.ts` and `src/services/reportingService.ts`.
- What would break or become insecure if this file were wrong: Jobs could run twice, stay queued forever, or fail without leaving any operational signal.
- What a junior engineer would likely miswrite here: Not marking the job `RUNNING` before starting work.
- What the current code still gets wrong: marking `RUNNING` is not the same as *claiming*. `markRunning()` updates `where: { id: jobId }` with no status condition (`src/repositories/backgroundJobRepository.ts:39-46`), after a separate `findMany` (`:24-37`). Two runners that list at the same time both process the job. The `RUNNING` status narrows the window; it does not close it.

## `prisma/schema.prisma`
- What it does: Defines the durable shape of the entire system, including workflow enums and cross-cutting tables like `AuditLog` and `BackgroundJob`.
- What calls it: Prisma Client generation, then every repository in `src/repositories/*.ts`.
- What it calls: No runtime modules; this is the schema source.
- What would break or become insecure if this file were wrong: The rest of the code would either fight the data model or encode missing guarantees in fragile application logic.
- What a junior engineer would likely miswrite here: Flattening workflow artifacts into the main table and losing history, traceability, or uniqueness constraints.

## Additional load-bearing files the original list skipped

### `src/lib/auth/session.ts`
- What it does: Turns the `x-demo-user-id` header (default `demo-channel-manager`) into a `RequestSession` by loading the user row (`:13-29`).
- What calls it: only `src/lib/http/route-handlers.ts:34`. The Vitest file mocks it (`tests/auth/createAuthedRoute.test.ts:5-7`).
- What it calls: `src/repositories/userRepository.ts:10-22`.
- What would break or become insecure if this file were wrong: it *is* the identity of every request. Today it trusts the header to choose the user (finding F2), which is acceptable only for a local demo.
- What a junior engineer would likely miswrite here: reading `role` straight from a header or cookie instead of from the database row.

### `src/lib/errors.ts`
- What it does: Defines the five `AppError` subclasses and `normalizeError()` (`:44-54`).
- What calls it: everything that throws, plus the wrapper at `src/lib/http/route-handlers.ts:43`.
- What it calls: `zod` (for `ZodError`). This single import is why none of the domain files can run without dependencies: they import `ConflictError` from here.
- What would break if this file were wrong: every client-visible status code.
- What a junior engineer would likely miswrite here: returning `error.message` for unknown errors, leaking internals. This file avoids that; its gap is the opposite one (it also drops the error without logging).

### `src/lib/time.ts`
- What it does: `currentQuarterLabel()` and `getQuarterBounds()` (`:7-24`), the only date logic in the app.
- What calls it: `src/app/api/reports/leaderboard/route.ts:14`, `src/services/dealRegistrationService.ts:142`, `src/services/mdfService.ts:161`, `src/services/backgroundJobService.ts:27`, `src/services/reportingService.ts:27`.
- What it calls: nothing.
- What would break if this file were wrong: every leaderboard number, silently. A local-time getter instead of `getUTCMonth()` would shift quarter boundaries by the server's offset.
- What a junior engineer would likely miswrite here: inclusive `23:59:59` end bounds. The real gap is input validation (finding F7, verified by running the copied function).

### `src/services/reportingService.ts`
- What it does: `computeScore()` (`:12-24`), `buildLeaderboardRows()` (`:26-60`), `getLeaderboard()` (`:63-89`), `refreshLeaderboardSnapshot()` (`:91-115`).
- What calls it: `src/app/api/reports/leaderboard/route.ts:15` and `src/services/backgroundJobService.ts:29`.
- What it calls: `src/repositories/reportingRepository.ts` and `src/lib/time.ts`.
- What would break if this file were wrong: partner rankings, which in a real PRM drive tier upgrades and incentive payouts.
- What a junior engineer would likely miswrite here: summing `Decimal` objects with `+` (string concatenation or `NaN`) instead of converting with `Number(...)` first, as `:33` and `:37` do.

### `src/lib/query/apiClient.ts`
- What it does: The single `fetch` wrapper for every hook (`:7-23`); unwraps `{ data }` and throws `payload.error` on non-2xx.
- What calls it: all five hooks in `src/hooks/`.
- What it calls: `fetch`.
- What would break if this file were wrong: the whole UI. Today it is also the reason the UI always acts as the default user: it never sets `x-demo-user-id` (finding F1). And it calls `response.json()` before checking `response.ok` (`:16-18`), so a non-JSON error page (for example a framework-level 404 HTML page) surfaces as a JSON parse error rather than the HTTP status.
- What a junior engineer would likely miswrite here: checking `response.ok` but discarding the server's `error` message.

## Blast-radius ranking

If you could only review five files before a release, the reading of this codebase suggests this order, by "how many requests break or leak if this file is wrong":

| Rank | File | Requests affected | Failure mode |
| --- | --- | --- | --- |
| 1 | `src/lib/http/route-handlers.ts` | all 13 handlers | auth bypass or raw errors |
| 2 | `src/lib/auth/session.ts` | all 13 handlers | wrong identity |
| 3 | `src/lib/auth/permissions.ts` | 11 handlers with a permission, plus both domain modules | privilege change |
| 4 | `src/lib/auth/visibility.ts` | 6 repository call sites (`partnerRepository` x2, `dealRepository` x2, `mdfRepository` x2) and 2 service guards | cross-partner leak |
| 5 | `src/domain/dealRegistration.ts` | deal transitions | approval bypass |

(11 = 13 handlers minus the two that pass `{}`: the deal transition route and the session route.)

## Exercises

1. **Junior — Goal:** for `src/lib/auth/visibility.ts`, list every caller. **Check:** the six repository call sites plus `src/services/dealRegistrationService.ts:46` and `src/services/mdfService.ts:49`; `certificationService` reaches it indirectly through `partnerService.getPartner()`.
2. **Mid — Goal:** explain why no file in `src/domain/` can be unit-tested without installing dependencies. **Check:** `src/domain/*.ts` -> `src/lib/errors.ts:1` -> `zod`. The scratch test worked around this by copying the logic and stubbing the two error classes.
3. **Senior — Goal:** propose one structural change that would let `src/domain/` run dependency-free. **Check:** move the `AppError` hierarchy into a file with no imports and keep only `normalizeError` (the `ZodError` check) in `src/lib/errors.ts`; domain files import the former.

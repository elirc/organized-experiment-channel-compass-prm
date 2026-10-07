# Request Lifecycle

Request: Create a new partner organization from the admin portal
1. `src/app/api/partners/route.ts` — `POST` is the HTTP entry file and delegates execution to `createAuthedRoute(...)`.
2. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` resolves the session through `getRequestSession()` and verifies `partner:manage`.
3. `src/lib/validation/partnerSchemas.ts` — `createPartnerSchema` enforces the slug, tier, agreement status, and date fields inside the route handler body.
4. `src/services/partnerService.ts` — `createPartner()` opens a transaction, generates IDs, and records `partner.created`.
5. `src/repositories/partnerRepository.ts` — `createPartner()` inserts `PartnerOrg` and nested `PartnerAgreement` rows in one write.
6. Returns `201` with `{ data: PartnerOrg & { agreements: PartnerAgreement[] } }`

Request: Move a submitted deal through channel approval
1. `src/app/api/deals/[dealId]/transition/route.ts` — `POST` is the HTTP entry file and delegates to `createAuthedRoute(...)`.
2. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` authenticates the caller but leaves the exact transition authorization to the domain/service layer.
3. `src/lib/validation/dealSchemas.ts` — `dealTransitionSchema.parse()` enforces valid status names and requires `rejectionReason` for rejected transitions inside the route handler body.
4. `src/services/dealRegistrationService.ts` — `transitionDeal()` loads the visible deal, calls `assertDealTransitionAllowed()`, starts a transaction, and records audit data.
5. `src/repositories/dealRepository.ts` — `updateStatus()` updates the canonical status row and `createApproval()` appends immutable approval history.
6. Returns `200` with `{ data: DealRegistration }`

Request: Reimburse an approved MDF request
1. `src/app/api/mdf-requests/[requestId]/reimburse/route.ts` — `POST` is the HTTP entry file and delegates to `createAuthedRoute(...)`.
2. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` authenticates the caller and checks `mdf:reimburse` before business logic runs.
3. `src/lib/validation/mdfSchemas.ts` — `reimburseMdfRequestSchema.parse()` validates payout amount and receipt URL inside the route handler body.
4. `src/services/mdfService.ts` — `reimburseRequest()` reloads the request, checks `assertMdfTransitionAllowed()`, verifies the reimbursement does not exceed `approvedAmount`, and opens a transaction.
5. `src/repositories/mdfRepository.ts` — `markReimbursed()` updates the request status and `createReimbursement()` inserts the one-to-one payout record.
6. Returns `201` with `{ data: MdfReimbursement }`

Request: Sales rep attempts to process background jobs without permission
1. `src/app/api/jobs/process/route.ts` — `POST` is the operator endpoint for queued jobs.
2. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` resolves the session and sees that the route requires `jobs:process`.
3. `src/lib/auth/permissions.ts` — `assertPermission()` throws `ForbiddenError` because `SALES_REP` is not mapped to `jobs:process`.
4. `src/services/backgroundJobService.ts` — not reached because the permission rejection happens first.
5. `src/repositories/backgroundJobRepository.ts` — not reached because the request never enters the service layer.
6. Returns `403` with `{ error, code: "FORBIDDEN", details: null }`

The summaries above are accurate but stop at file level. The sections below repeat the same lifecycle at line level, add the three requests the summaries skip, and then show where the lifecycle can go wrong.

## The shared envelope every request passes through

All 13 handlers are created by `createAuthedRoute()`:

```ts
  return async (request: Request, nextContext?: NextRouteContext<TParams>): Promise<Response> => {
    try {
      const session = await getRequestSession(request);

      if (options.permission) {
        assertPermission(session, options.permission);
      }

      const params = nextContext ? await nextContext.params : ({} as TParams);
      return await handler({ request, params, session });
    } catch (error) {
```

(`src/lib/http/route-handlers.ts:32-42`.) Three ordering facts follow directly from this code:

1. **Session before permission before params before body.** A request with an unknown user ID fails with 401 before the body is even read.
2. **Validation happens inside the handler**, after the permission check. So a wrong-role caller with a malformed body gets 403, not 400.
3. **`return await` matters.** Because the handler's promise is awaited inside the `try` (`:41`), errors thrown asynchronously by services are caught here. A plain `return handler(...)` would let rejections escape the `catch`.

Error mapping (`src/lib/errors.ts:14-54`):

| Thrown | Status | `code` | Typical origin |
| --- | --- | --- | --- |
| `UnauthorizedError` | 401 | `UNAUTHORIZED` | `src/lib/auth/session.ts:18` |
| `ForbiddenError` | 403 | `FORBIDDEN` | `assertPermission` (`src/lib/auth/permissions.ts:84`), `assertPartnerOwnership` (`src/lib/auth/visibility.ts:15`) |
| `NotFoundError` | 404 | `NOT_FOUND` | services after a scoped `findVisibleById` returns `null` |
| `ConflictError` | 409 | `CONFLICT` | illegal transition (`src/domain/*.ts`), over-reimbursement (`src/services/mdfService.ts:137`) |
| `ZodError` | 400 | `VALIDATION_ERROR` | any `.parse()` in a route; `details` is `error.flatten()` |
| anything else | 500 | `INTERNAL_SERVER_ERROR` | Prisma errors, bad JSON body (`request.json()` throws a `SyntaxError`), bugs |

Note the last row: a request with a malformed JSON body produces a 500, not a 400, because `await request.json()` throws a plain `SyntaxError` before Zod runs.

## Line-level: create a partner

1. `src/app/api/partners/route.ts:21` wraps with `{ permission: "partner:manage" }`.
2. `:22` `createPartnerSchema.parse(await request.json())`. The schema (`src/lib/validation/partnerSchemas.ts:11-23`) lowercases nothing; it **rejects** uppercase slugs with the regex at `:17`. `portalAccessEnabled` defaults to `true` (`:20`). The two dates are coerced with `z.coerce.date()` and not compared.
3. `src/services/partnerService.ts:36` repeats `assertPermission(session, "partner:manage")`.
4. `:38` opens `db.$transaction`; `:39-46` calls `partnerRepository.createPartner()` with two fresh UUIDs (partner and agreement) spread over the input.
5. `src/repositories/partnerRepository.ts:83-106` creates the `PartnerOrg` with a nested `agreements.create`, so both rows are inserted in one Prisma call; `commercialTerms` is set to `{ programTier: input.tier }` (`:97-99`).
6. `src/services/partnerService.ts:48-60` writes the `partner.created` audit row through `tx`.
7. `src/app/api/partners/route.ts:26` returns `201 { data: partner }` including `agreements` (because of `include: { agreements: true }` at `src/repositories/partnerRepository.ts:103-105`).

## Line-level: transition a deal

1. `src/app/api/deals/[dealId]/transition/route.ts:13` wraps with `{}`: any resolved user passes the envelope.
2. `:14` parses `dealTransitionSchema` (`src/lib/validation/dealSchemas.ts:25-37`). The refinement at `:31-37` requires a non-blank `rejectionReason` only when `nextStatus === "REJECTED"`.
3. `src/services/dealRegistrationService.ts:91` loads the deal via `dealRepository.findVisibleById()`, whose `where` includes the visibility filter (`src/repositories/dealRepository.ts:84-87`). Out-of-scope -> `null` -> `NotFoundError` (`src/services/dealRegistrationService.ts:93-95`).
4. `:97` `assertDealTransitionAllowed(session, currentDeal.status, input.nextStatus)`: edge check, then the per-edge permission.
5. `:99` opens the transaction. Inside: `updateStatus()` (`:100-107`), `createApproval()` with `fromStatus: currentDeal.status` (`:109-118`), audit `deal.transitioned` (`:121-133`), and, only if the new status is `APPROVED`, a `LEADERBOARD_REFRESH` job (`:135-150`).
6. The route returns `200 { data: updatedDeal }` (`src/app/api/deals/[dealId]/transition/route.ts:18`). The returned object comes from `dealRegistration.update` with no `include` (`src/repositories/dealRepository.ts:133-145`), so it has no `partnerOrg` or `approvals`; the UI relies on the query invalidation in `src/hooks/useDeals.ts:48-51` to refetch them.

## Line-level: reimburse an MDF request

1. `src/app/api/mdf-requests/[requestId]/reimburse/route.ts:13-14` wraps with `mdf:reimburse`.
2. `:16` parses `reimburseMdfRequestSchema` (`src/lib/validation/mdfSchemas.ts:42-45`): positive `amount`, URL-shaped `receiptUrl`.
3. `src/services/mdfService.ts:128` reloads the request with the visibility filter; `null` -> 404 (`:130-132`).
4. `:134` `assertMdfTransitionAllowed(session, request.status, "REIMBURSED")`: only `APPROVED -> REIMBURSED` is legal, and it needs `mdf:reimburse` (checked a second time; the route already checked it).
5. `:136-138` rejects if `approvedAmount` is missing or the requested amount exceeds it. Note: **less than** the approved amount is accepted and the request is still marked fully `REIMBURSED`; partial reimbursements cannot be topped up later because `REIMBURSED` has no outgoing edge.
6. `:140` opens the transaction: `markReimbursed()` (`:141`), `createReimbursement()` (`:143-153`), job enqueue (`:155-168`), audit `mdf.reimbursed` (`:170-182`).
7. The route returns `201 { data: reimbursement }` (`src/app/api/mdf-requests/[requestId]/reimburse/route.ts:19`).

## Request the summaries skip: read the leaderboard

1. `src/app/api/reports/leaderboard/route.ts:13` wraps with `reports:view`.
2. `:14` reads `?quarter=` or falls back to `currentQuarterLabel(new Date())` (`src/lib/time.ts:7-11`, UTC-based). **No validation** of the label.
3. `src/services/reportingService.ts:64` loads snapshot rows for that quarter. If there is at least one (`:66`), it returns `source: "snapshot"` immediately.
4. Otherwise `buildLeaderboardRows(quarter)` (`:26-60`) calls `getQuarterBounds()` (`src/lib/time.ts:13-24`) and `reportingRepository.listPartnerMetricInputs(start, end)` (`src/repositories/reportingRepository.ts:37-81`), then scores and sorts in memory.
5. Returns `200 { data: { source, quarter, rows } }`.

## Request the summaries skip: process jobs

1. `src/app/api/jobs/process/route.ts:12` wraps with `jobs:process` (PLATFORM_ADMIN, FINANCE_MANAGER).
2. `src/services/backgroundJobService.ts:13` lists up to 25 `QUEUED` jobs whose `availableAt <= now` (`src/repositories/backgroundJobRepository.ts:24-37`).
3. For each job, sequentially: `markRunning` (`src/services/backgroundJobService.ts:17`), dispatch (`:20-30`), then `markSucceeded` (`:32`) or `markFailed` with the error message (`:34-37`).
4. Returns `200 { data: [{ jobId, status, detail? }] }`. A job of an unknown type would be marked `SUCCEEDED` without doing anything, because the dispatch is an `if` with no `else` (`:20-30`); today `JobType` has a single value (`prisma/schema.prisma:55-57`), so this is latent.

## Request the summaries skip: read the session

`src/app/api/session/route.ts:12-20` returns the session spread plus `permissions: listPermissionsForRole(session.role)`. This is what `src/hooks/useSession.ts` would use to hide buttons, but no component calls `useSession()` (grep finds it only in its own file), so the UI does not currently hide actions the user cannot perform.

## Where the lifecycle can go wrong (verified findings)

### F3: read-then-write race on transitions

The current status is read **before** the transaction (`src/services/dealRegistrationService.ts:91`) and the update is keyed on `id` only:

```ts
    return executor.dealRegistration.update({
      where: { id: input.dealId },
```

(`src/repositories/dealRepository.ts:133-134`.) Timeline for two channel managers clicking "Channel approve" at once:

| t | Request A | Request B |
| --- | --- | --- |
| 1 | reads status `SALES_APPROVED` | |
| 2 | | reads status `SALES_APPROVED` |
| 3 | domain check passes | domain check passes |
| 4 | tx: update -> `APPROVED`, approval row, audit, job | |
| 5 | | tx: update -> `APPROVED`, second approval row, audit, second job |

Both succeed. Result: two `DealApproval` rows `SALES_APPROVED -> APPROVED`, two audit events, two leaderboard jobs. Worse, if B had chosen `REJECTED`, the deal ends `REJECTED` with history showing both an approval and a rejection from the same starting state, and a refresh job already queued for an approval that was overwritten. `decideRequest()` has the same shape (`src/services/mdfService.ts:90` read, `:98` transaction, `src/repositories/mdfRepository.ts:108-109` update by id). For reimbursements, the `@unique requestId` (`prisma/schema.prisma:193`) makes the second `createReimbursement` fail, the transaction rolls back, and the loser receives a 500 (unmapped Prisma error).

Fix pattern: inside the transaction, `updateMany({ where: { id, status: currentStatus }, ... })` and throw `ConflictError` when `count === 0`; or `SELECT ... FOR UPDATE` via raw SQL. Not run: needs Prisma and Postgres.

### F4: the comment that disagrees with the code

```ts
    if (!request.approvedAmount || input.amount > Number(request.approvedAmount)) {
      throw new ConflictError("Reimbursements cannot exceed the approved MDF amount.");
    }

    return db.$transaction(async (tx) => {
```

(`src/services/mdfService.ts:136-140`), while the comment at `:184` says payment-adjacent flows "should always validate against the approved amount inside the same transaction". Since no transition leaves `APPROVED` except `REIMBURSED`, `approvedAmount` cannot change between the check and the write in this codebase, so the practical risk is low. The lesson is that the comment describes a rule the code does not follow; reviewers should not trust "SENIOR NOTE" comments without reading the lines around them.

### F7: unvalidated quarter strings

`getQuarterBounds()` splits on `"-Q"` and trusts the numbers (`src/lib/time.ts:14-20`). The scratch test (test 8) showed `"2026-Q5"` -> start `2027-01-01`, `"2026-Q0"` and `"2026-Q"` -> start `2025-10-01`, and `"2026"` -> `Invalid Date`. The Reports page sends each keystroke of a free-text input (`src/app/(dashboard)/reports/page.tsx:21`, `src/hooks/useLeaderboard.ts:9-10`), so typing over `2026-Q2` produces a burst of requests for partial labels. `Invalid Date` reaches Prisma as a filter value and becomes a 500; the off-range labels silently return a different quarter's data labelled with the typed string. Fix: validate with a regex such as `/^\d{4}-Q[1-4]$/` in the route and return 400.

## Debugging scenarios

1. **Symptom:** clicking "Submit" on a draft deal does nothing.
   **Where to look:** browser network tab -> `POST /api/deals/<id>/transition` -> 403 body `"Role CHANNEL_MANAGER cannot perform deal:submit."` (message format from `src/lib/auth/permissions.ts:84`).
   **Cause:** the UI sends no `x-demo-user-id` (`src/lib/query/apiClient.ts:8-14`), so it acts as the default channel manager, who lacks `deal:submit`. No page renders mutation errors.
2. **Symptom:** a deal has two identical `SALES_APPROVED -> APPROVED` approval rows.
   **Where to look:** `src/services/dealRegistrationService.ts:91-118`.
   **Cause:** F3, two concurrent transitions both passed the pre-transaction status check.
3. **Symptom:** `POST /api/deals` with a typo'd `assignedSalesRepId` returns 500.
   **Where to look:** `src/lib/validation/dealSchemas.ts:17` (only `min(3)`), then the foreign key at `prisma/schema.prisma:142`.
   **Cause:** the ID is not checked to exist; the FK violation is a Prisma error and `normalizeError` maps it to 500 (`src/lib/errors.ts:53`).
4. **Symptom:** reimbursing returns 409 "Reimbursements cannot exceed the approved MDF amount." even though amount equals the request amount.
   **Where to look:** `src/services/mdfService.ts:136`; compare with the request's `approvedAmount`, not `amountRequested`.
   **Cause:** finance approved less than requested. Note the MDF page reimburses `Number(request.approvedAmount)` (`src/components/mdf/MdfTable.tsx:56`), so through the UI this only happens if the caller edits the amount.
5. **Symptom:** the leaderboard shows `source: "snapshot"` and ignores a certification you just recorded.
   **Where to look:** `src/services/reportingService.ts:64-81` and `src/services/certificationService.ts:32-61`.
   **Cause:** snapshots win whenever they exist, and recording a certification enqueues no refresh job (F6).

## Exercises (junior -> senior)

1. **Goal:** predict the status code for a `SALES_REP` posting `{}` to `/api/jobs/process`.
   **Check:** 403, because the permission check (`src/lib/http/route-handlers.ts:36-38`) runs before any body handling; this route does not read a body at all.
2. **Goal:** predict the status code for an invalid JSON body sent to `POST /api/deals` by an allowed user.
   **Check:** 500, because `request.json()` throws a `SyntaxError`, which is neither `AppError` nor `ZodError` (`src/lib/errors.ts:44-54`). Then propose the one-line change in `normalizeError` that makes it a 400.
3. **Goal:** write the conditional update that closes F3 for deals.
   **Check:** your repository method takes `fromStatus`, uses `updateMany` with `status: fromStatus` in the `where`, and the service throws `ConflictError` on `count === 0` before writing the approval row. (Not run: needs deps.)
4. **Goal (senior):** decide whether partial MDF reimbursement should be supported.
   **Check:** a written decision that either rejects `amount < approvedAmount` explicitly, or adds a `PARTIALLY_REIMBURSED` state plus a one-to-many reimbursement table, and explains what happens to the `@unique requestId` constraint.

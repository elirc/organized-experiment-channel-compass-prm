# Flow Traces

Read this first: the browser UI always acts as `demo-channel-manager`, because `apiFetch()` sends no `x-demo-user-id` header (`src/lib/query/apiClient.ts:8-14`) and `getRequestSession()` falls back to that ID (`src/lib/auth/session.ts:11,14`). Flows below that need another role (submit, sales approve, every MDF action) are correct about the code path, but **from the UI they stop at a 403**; to run them you must call the API with the header. Each affected flow says so. Line-level detail and four extra flows are at the end of this page.

## Flow: Partner onboarding from the admin page
1. `src/app/(dashboard)/partners/page.tsx` — the form submit calls `createPartner.mutate(form)`.
2. `src/hooks/usePartners.ts` — `createPartner` fires `POST /api/partners`.
3. `src/app/api/partners/route.ts` — the route file delegates to `createAuthedRoute({ permission: "partner:manage" }, ...)`.
4. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` resolves the session and calls `assertPermission(session, "partner:manage")`.
5. `src/lib/validation/partnerSchemas.ts` — `createPartnerSchema.parse()` validates the payload inside the route handler body.
6. `src/services/partnerService.ts` — `createPartner()` starts a transaction and calls `partnerRepository.createPartner()`.
7. `src/repositories/partnerRepository.ts` — `createPartner()` inserts `PartnerOrg` and nested `PartnerAgreement`.
8. `src/lib/audit/auditLogger.ts` — `recordAuditEvent()` writes `partner.created` inside the same transaction.
9. Returns `201` with the created partner row and its nested agreement.

## Flow: Deal moves from draft to submitted
1. `src/app/(dashboard)/deals/page.tsx` — the action button calls `transitionDeal.mutate({ dealId, nextStatus: "SUBMITTED" })`.
2. `src/hooks/useDeals.ts` — `transitionDeal` fires `POST /api/deals/[dealId]/transition`.
3. `src/app/api/deals/[dealId]/transition/route.ts` — the route file delegates to `createAuthedRoute({}, ...)`.
4. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` resolves the session before the handler body runs.
5. `src/lib/validation/dealSchemas.ts` — `dealTransitionSchema.parse()` validates the transition payload.
6. `src/services/dealRegistrationService.ts` — `transitionDeal()` loads the current deal via `dealRepository.findVisibleById()`.
7. `src/domain/dealRegistration.ts` — `assertDealTransitionAllowed()` verifies `DRAFT -> SUBMITTED` and enforces `deal:submit`.
8. `src/repositories/dealRepository.ts` — `updateStatus()` sets the new status and `createApproval()` appends approval history.
9. `src/lib/audit/auditLogger.ts` — `recordAuditEvent()` persists `deal.transitioned`.
10. Returns `200` with the updated deal.

From the UI this flow stops at step 7 with a 403, because the default `CHANNEL_MANAGER` lacks `deal:submit`. Only PLATFORM_ADMIN, PARTNER_ADMIN, and PARTNER_SELLER can submit (computed by the scratch test).

## Flow: Deal moves from sales-approved to approved and schedules reporting work
1. `src/app/(dashboard)/deals/page.tsx` — the user clicks the “Channel approve” action rendered by `DealBoard`.
2. `src/hooks/useDeals.ts` — `transitionDeal` fires `POST /api/deals/[dealId]/transition`.
3. `src/app/api/deals/[dealId]/transition/route.ts` — the route file delegates to `createAuthedRoute({}, ...)`.
4. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` resolves the session before the handler body runs.
5. `src/lib/validation/dealSchemas.ts` — `dealTransitionSchema.parse()` validates `nextStatus: "APPROVED"`.
6. `src/services/dealRegistrationService.ts` — `transitionDeal()` calls `assertDealTransitionAllowed()` and starts a transaction.
7. `src/domain/dealRegistration.ts` — `assertDealTransitionAllowed()` requires `deal:approve_channel` for `SALES_APPROVED -> APPROVED`.
8. `src/repositories/dealRepository.ts` — `updateStatus()` sets `approvedAt` and `createApproval()` stores the immutable transition record.
9. `src/repositories/backgroundJobRepository.ts` — `create()` enqueues a `LEADERBOARD_REFRESH` job for the current quarter.
10. Returns `200` with the approved deal.

## Flow: MDF reimbursement from the finance workflow
1. `src/app/(dashboard)/mdf/page.tsx` — the “Reimburse” button calls `reimburseRequest.mutate({ requestId, amount, receiptUrl })`.
2. `src/hooks/useMdfRequests.ts` — `reimburseRequest` fires `POST /api/mdf-requests/[requestId]/reimburse`.
3. `src/app/api/mdf-requests/[requestId]/reimburse/route.ts` — the route file delegates to `createAuthedRoute({ permission: "mdf:reimburse" }, ...)`.
4. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` authenticates the caller and checks `mdf:reimburse`.
5. `src/lib/validation/mdfSchemas.ts` — `reimburseMdfRequestSchema.parse()` validates the payload.
6. `src/services/mdfService.ts` — `reimburseRequest()` reloads the request through the visibility-scoped `findVisibleById()` (`:128`).
7. `src/domain/mdfRequest.ts` — `assertMdfTransitionAllowed()` verifies `APPROVED -> REIMBURSED` and enforces `mdf:reimburse` (called at `src/services/mdfService.ts:134`).
8. `src/services/mdfService.ts` — only then verifies the amount does not exceed `approvedAmount` (`:136-138`). (Correction: an earlier version listed the amount check before the transition check; the code runs the transition check first, so reimbursing an already-`REIMBURSED` request returns 409 "Cannot move an MDF request..." rather than the amount message.)
9. `src/repositories/mdfRepository.ts` — inside the transaction, `markReimbursed()` updates the parent request and `createReimbursement()` inserts the payout record.
10. `src/repositories/backgroundJobRepository.ts` — `create()` queues leaderboard refresh work for reporting, followed by the `mdf.reimbursed` audit row.
11. Returns `201` with the created reimbursement.

From the UI this flow stops at step 4 with a 403: `CHANNEL_MANAGER` lacks `mdf:reimburse`.

## Flow: Leaderboard read with live fallback
1. `src/app/(dashboard)/reports/page.tsx` — changing the quarter input causes `useLeaderboard(quarter)` to refetch.
2. `src/hooks/useLeaderboard.ts` — `useQuery` requests `GET /api/reports/leaderboard?quarter=...`.
3. `src/app/api/reports/leaderboard/route.ts` — the route file delegates to `createAuthedRoute({ permission: "reports:view" }, ...)`.
4. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` authenticates the request and checks `reports:view`.
5. `src/app/api/reports/leaderboard/route.ts` — the handler body chooses the requested quarter or `currentQuarterLabel(new Date())`.
6. `src/services/reportingService.ts` — `getLeaderboard()` first calls `reportingRepository.listLeaderboardSnapshots(quarter)`.
7. `src/repositories/reportingRepository.ts` — if snapshot rows exist they are returned; otherwise `listPartnerMetricInputs(start, end)` supplies live inputs.
8. `src/services/reportingService.ts` — `buildLeaderboardRows()` computes the score and shapes the response.
9. Returns `200` with `{ source: "snapshot" | "live", quarter, rows }`.

## Flow: Unauthorized operator call is rejected before any job runs
1. `tests/auth/createAuthedRoute.test.ts` — the test creates a protected handler requiring `jobs:process`.
2. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` resolves the mocked session and calls `assertPermission()`.
3. `src/lib/auth/permissions.ts` — `assertPermission()` rejects the `SALES_REP` role for `jobs:process`.
4. `src/lib/errors.ts` — `normalizeError()` converts the thrown `ForbiddenError` into a structured API error.
5. `src/services/backgroundJobService.ts` — no function is reached because the request is rejected at the auth boundary.
6. `src/repositories/backgroundJobRepository.ts` — no query is reached for the same reason.
7. Returns `403` with `{ error, code: "FORBIDDEN" }`.
8. The test asserts that the endpoint stays closed to the wrong role.

## Flow: Queued leaderboard refresh job is processed asynchronously
1. `src/app/api/jobs/process/route.ts` — the operator endpoint calls `backgroundJobService.processDueJobs()`.
2. `src/lib/http/route-handlers.ts` — `createAuthedRoute()` authenticates the operator and verifies `jobs:process`.
3. `src/services/backgroundJobService.ts` — `processDueJobs()` loads queued work through `backgroundJobRepository.listDueJobs()`.
4. `src/repositories/backgroundJobRepository.ts` — `markRunning()` updates the job status before processing starts.
5. `src/services/backgroundJobService.ts` — the service dispatches `LEADERBOARD_REFRESH` jobs to `reportingService.refreshLeaderboardSnapshot()`.
6. `src/services/reportingService.ts` — `refreshLeaderboardSnapshot()` recomputes rows and calls `reportingRepository.upsertSnapshot()` for each partner.
7. `src/repositories/backgroundJobRepository.ts` — `markSucceeded()` or `markFailed()` captures the final operational state.
8. Returns `200` with an array of per-job outcomes.

There is no scheduler in this repo and no UI button for this endpoint (no hook calls `/api/jobs/process`), so jobs only run when someone with `jobs:process` (PLATFORM_ADMIN or FINANCE_MANAGER) calls it.

## Line-level detail for the flows above

### Partner onboarding, by line

| Step | Location | What happens |
| --- | --- | --- |
| UI submit | `src/app/(dashboard)/partners/page.tsx:32-35` | `createPartner.mutate(form as any)`; the form only exposes name, slug, tier (`:37-44`); agreement status and both dates are fixed defaults in state (`:10-18`). |
| Hook | `src/hooks/usePartners.ts:25-34` | `POST /api/partners`, then invalidate `["partners"]`. |
| Route | `src/app/api/partners/route.ts:21-27` | wrapper with `partner:manage`, parse, call service, `201`. |
| Service | `src/services/partnerService.ts:35-64` | permission again, transaction, repository insert, audit. |
| Repository | `src/repositories/partnerRepository.ts:81-107` | nested create of org plus agreement. |

The `as any` at `:34` exists because `useState` infers `tier: string`, which does not match the hook's union type. It hides type errors only; the server still validates.

### Deal transition, by line

| Step | Location | What happens |
| --- | --- | --- |
| Button | `src/components/deals/DealBoard.tsx:46-56` | buttons come from `nextActionMap[deal.status]` (`:1-18`), a client copy of the edges; it does not consider role. |
| Page handler | `src/app/(dashboard)/deals/page.tsx:50-56` | adds `rejectionReason: "Rejected during demo workflow."` when `nextStatus === "REJECTED"`, which satisfies the schema refinement. |
| Hook | `src/hooks/useDeals.ts:42-52` | `POST /api/deals/${dealId}/transition`; on success invalidates `["deals"]` and `["leaderboard"]`. |
| Route | `src/app/api/deals/[dealId]/transition/route.ts:13-19` | `{}` permission, parse, service. |
| Service | `src/services/dealRegistrationService.ts:90-155` | scoped load, domain check, transaction with four writes. |

`nextActionMap` duplicates `allowedTransitions` from `src/domain/dealRegistration.ts:12-20`. They match today (compared entry by entry), but nothing ties them together; if the server adds an edge, the UI will not offer it.

### Leaderboard read, by line

| Step | Location | What happens |
| --- | --- | --- |
| Input | `src/app/(dashboard)/reports/page.tsx:9,21` | default `"2026-Q2"`; free-text input with no validation. |
| Hook | `src/hooks/useLeaderboard.ts:8-11` | query key `["leaderboard", quarter]`, so each typed value is its own cached query; the value is interpolated into the URL without `encodeURIComponent`. |
| Route | `src/app/api/reports/leaderboard/route.ts:13-18` | quarter or current quarter; no session passed down. |
| Service | `src/services/reportingService.ts:63-89` | snapshot first, live fallback. |

## Additional flow: record a certification (API only)

1. No UI calls this route (grep for `certification` in `src/hooks` returns nothing); use a REST client with a `CHANNEL_MANAGER` or `PLATFORM_ADMIN` user.
2. `src/app/api/partners/[partnerId]/certifications/route.ts:13-14` — wrapper with `certification:manage`.
3. `:16` — `recordCertificationSchema.parse()` (`src/lib/validation/certificationSchemas.ts:11-16`): `definitionId` min length 3, status `ACTIVE|EXPIRED`, two coerced dates.
4. `src/services/certificationService.ts:29` — `assertPermission` again; `:30` — `partnerService.getPartner(session, partnerId)` throws 404 if the partner is not visible.
5. `:32-61` — transaction: `certificationRepository.createRecord()` (returns the record with its `definition` included, `src/repositories/certificationRepository.ts:20-26`) and the `certification.recorded` audit row.
6. Returns `201 { data: record }`.
7. Not done: no leaderboard refresh is enqueued, so an existing snapshot for the quarter keeps the old certification count.

Failure modes: unknown `definitionId` -> foreign-key error -> 500 (not 404); `expiresAt` before `achievedAt` -> accepted.

## Additional flow: create a deal

1. `src/app/(dashboard)/deals/page.tsx:32-35` — submit calls `createDeal.mutate(form)`; the form state pre-fills `partner-acme`, `demo-sales-rep`, `demo-channel-manager`, and `closeDate: "2026-06-30"` (`:10-18`), and exposes only three inputs (`:37-39`).
2. `src/hooks/useDeals.ts:31-40` — `POST /api/deals`, invalidate `["deals"]`.
3. `src/app/api/deals/route.ts:21-26` — `deal:create` wrapper, `createDealSchema.parse`, service, `201`.
4. `src/services/dealRegistrationService.ts:45` permission, `:46` `assertPartnerOwnership`, `:48-52` scoped partner lookup (404 if not visible).
5. `:54-87` — transaction: insert with hard-coded `status: "DRAFT"` (`:62`) and the `deal.created` audit row.

The client cannot choose the initial status: `createDealSchema` (`src/lib/validation/dealSchemas.ts:11-19`) has no `status` field and Zod's default `object` strips unknown keys.

## Additional flow: finance approves an MDF request

1. `src/components/mdf/MdfTable.tsx:42-51` — "Approve" is rendered only for `SUBMITTED` rows and passes `Number(request.amountRequested)` as the amount (`:46`). There is no "Reject" button.
2. `src/app/(dashboard)/mdf/page.tsx:23-29` — `decideRequest.mutate({ requestId, nextStatus: "APPROVED", approvedAmount: amount })`.
3. `src/hooks/useMdfRequests.ts:34-51` — `POST /api/mdf-requests/${requestId}/decision`, invalidate `["mdf-requests"]` only (not the leaderboard, correctly, since approval does not change the score).
4. `src/app/api/mdf-requests/[requestId]/decision/route.ts:13-20` — `mdf:decide` wrapper; `mdfDecisionSchema` requires `approvedAmount` for approvals and a non-blank `rejectionReason` for rejections (`src/lib/validation/mdfSchemas.ts:21-40`).
5. `src/services/mdfService.ts:89-125` — scoped load, `assertMdfTransitionAllowed`, transaction: `decideRequest()` sets status, `approvedAmount`, `rejectionReason`, `decidedAt` (`src/repositories/mdfRepository.ts:107-117`), then the `mdf.decided` audit row.

Gap: nothing checks `approvedAmount <= amountRequested`. Finance can approve more than was requested. From the UI the flow stops at step 4 with a 403 (`CHANNEL_MANAGER` lacks `mdf:decide`).

## Additional flow: sales rep rejects a submitted deal (API only)

1. Call `POST /api/deals/<id>/transition` with header `x-demo-user-id: demo-sales-rep` and body `{ "nextStatus": "REJECTED", "rejectionReason": "Duplicate registration" }`.
2. `src/lib/validation/dealSchemas.ts:31-37` passes because the reason is non-blank. Omit it and the response is 400 with `details.fieldErrors.rejectionReason`.
3. `src/domain/dealRegistration.ts:46-50` picks `deal:approve_sales` because the current status is `SUBMITTED`; `SALES_REP` has it.
4. `src/repositories/dealRepository.ts:143` stores `rejectionReason`; `src/services/dealRegistrationService.ts:116` uses `input.note ?? input.rejectionReason` as the approval row's note, so the reason appears in the approval trail rendered at `src/components/deals/DealBoard.tsx:63-66`.
5. No job is enqueued (`:135` only fires for `APPROVED`).

## Debugging by flow

| Flow | Symptom | Where to look | Cause |
| --- | --- | --- | --- |
| Onboarding | 400 with `fieldErrors.slug` | `src/lib/validation/partnerSchemas.ts:13-17` | uppercase or spaces in slug; the regex allows only `[a-z0-9-]`. |
| Onboarding | 500 on the second click of "Create partner" | `prisma/schema.prisma:87` | form default `slug: "acme-north"` (`src/app/(dashboard)/partners/page.tsx:12`) already exists; unique violation is unmapped. |
| Deal submit | 403 from the UI | `src/lib/auth/permissions.ts:32-42` | default user lacks `deal:submit`. |
| Deal approve | duplicate approval rows | `src/services/dealRegistrationService.ts:91,99` | read-then-write race (F3). |
| MDF create | 403 from the UI | `src/app/api/mdf-requests/route.ts:21` | default user lacks `mdf:create`. |
| Leaderboard | values do not change after a deal closes as won | `src/repositories/reportingRepository.ts:42` | only `status: "APPROVED"` deals count (F5). |
| Leaderboard | 500 while typing in the quarter box | `src/lib/time.ts:14-20` | a partial label like `2026` produces `Invalid Date` (F7). |
| Jobs | jobs pile up `QUEUED` | no scheduler; `src/app/api/jobs/process/route.ts` | someone must call the endpoint. |

## Exercises

1. **Junior — Goal:** trace "Create draft deal" and name the line that fixes the initial status. **Check:** `src/services/dealRegistrationService.ts:62`.
2. **Mid — Goal:** explain why reimbursing twice returns 409 but two *simultaneous* reimbursements return 201 and 500. **Check:** the first case fails the edge check (`src/domain/mdfRequest.ts:25-27`, `REIMBURSED` has no edges); the second passes the check in both requests and the `@unique requestId` (`prisma/schema.prisma:193`) fails the loser inside the transaction, which `normalizeError` maps to 500.
3. **Senior — Goal:** make the UI role-aware without duplicating the matrix. **Check:** components read `permissions` from `GET /api/session` (`src/app/api/session/route.ts:14-19`, currently unused by any component) and hide actions the user cannot take; the server checks stay unchanged.

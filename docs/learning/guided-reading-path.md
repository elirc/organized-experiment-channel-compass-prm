# Guided Reading Path

**Scope and expansion cap.** This repo has 60 files under `src/`, 10 API route files (13 handlers), one Prisma schema plus seed, and 4 Vitest files with one test each, about 3,500 lines in total. The docs were expanded about 2.7x overall (6,997 -> ~19,100 words) with line-referenced traces, verified findings, and exercises. **Expansion is capped at ~2.7x:** the codebase is small enough that more material would repeat the same files. All 107 lines inside quoted ```` ```ts ```` blocks were machine-checked to appear verbatim in the source. Every `file:line` below was re-read against the source. Checks marked "ran" were executed with `node --experimental-strip-types --test` on code copied verbatim from the repo (11/11 passed; see `docs/learning/testing-rationale.md`). Nothing that needs `zod`, Prisma, Next.js, or Vitest was run, because no dependencies are installed.

**How to use this path.** Steps 1-15 are the original reading order. Each step now ends with a **Goal / Check** pair so you can tell whether you actually absorbed it. Steps 16-19 are additions covering files the original path skipped. A suggested pace is steps 1-7 in a first sitting (the security model) and steps 8-19 in a second (workflows, reporting, UI).

## Step 1 — `prisma/schema.prisma`
**Why read this:** This is the contract for every important entity, relationship, workflow enum, audit table, and async job table.
**What to look for:** Notice how `partnerOrgId` anchors partner-owned data, and how `DealApproval`, `MdfReimbursement`, `AuditLog`, and `BackgroundJob` are modeled as separate records instead of hidden JSON blobs.
**What to trace:** This file feeds `src/repositories/*.ts`, especially `src/repositories/dealRepository.ts`, `src/repositories/mdfRepository.ts`, and `src/repositories/reportingRepository.ts`.
**What a junior would likely miss:** Derived tables like `LeaderboardSnapshot` are still part of the architecture even though they are not source-of-truth entities.
**Goal:** name the four uniqueness guarantees in the schema. **Check:** `User.email` (`:68`), `PartnerOrg.slug` (`:87`), `MdfReimbursement.requestId` (`:193`), `@@unique([quarter, partnerOrgId])` (`:216`), and nothing else (grep for `@unique` returns exactly those four lines).

## Step 2 — `src/types/auth.ts`
**Why read this:** It defines the shape that the rest of the app trusts for request identity.
**What to look for:** `RequestSession` is intentionally small: user ID, display name, role, email, and `partnerOrgId`. (Correction: `partnerOrgId` is not optional; it is a required key typed `string | null`, `src/types/auth.ts:17`. Internal users carry `null`.)
**What to trace:** `src/lib/auth/session.ts` creates this type; `src/lib/http/route-handlers.ts`, `src/lib/auth/permissions.ts`, and services consume it.
**What a junior would likely miss:** Letting the session type grow with unrelated fields is how implicit coupling creeps into a backend.
**Goal:** explain where each `RequestSession` field comes from. **Check:** you map them to the `select` in `src/repositories/userRepository.ts:14-20` and the renaming `name -> displayName` in `src/lib/auth/session.ts:25`.

## Step 3 — `src/lib/auth/permissions.ts`
**Why read this:** This is the centralized RBAC matrix.
**What to look for:** `rolePermissionMatrix`, `assertPermission()`, and the difference between roles and permissions.
**What to trace:** Routes call it via `src/lib/http/route-handlers.ts`; domain files call it from `src/domain/dealRegistration.ts` and `src/domain/mdfRequest.ts`.
**What a junior would likely miss:** A route-level permission check does not replace workflow-level permission logic.
**Goal:** find the internal roles that can create a deal but cannot submit it. **Check:** `CHANNEL_MANAGER` and `SALES_REP` (`src/lib/auth/permissions.ts:32-51`). The scratch test computed `DRAFT -> SUBMITTED` as allowed only for PLATFORM_ADMIN, PARTNER_ADMIN, PARTNER_SELLER (ran, passed).

## Step 4 — `src/lib/auth/visibility.ts`
**Why read this:** This is the data-isolation boundary for partner users.
**What to look for:** `buildPartnerVisibilityFilter()`, `buildOwnedRecordVisibilityFilter()`, and `assertPartnerOwnership()`.
**What to trace:** These helpers are used in `src/repositories/partnerRepository.ts`, `src/repositories/dealRepository.ts`, `src/repositories/mdfRepository.ts`, `src/services/dealRegistrationService.ts`, and `src/services/mdfService.ts`.
**What a junior would likely miss:** Query scoping is separate from permission checks; you need both.
**Goal:** say what a partner session with `partnerOrgId: null` sees. **Check:** nothing, because of the sentinel `"__no_access_partner__"` (`src/lib/auth/visibility.ts:11`, used at `:25` and `:34`). Ran: the scratch test asserts the sentinel filter.

## Step 5 — `src/lib/http/route-handlers.ts`
**Why read this:** It is the shared HTTP edge for auth, errors, and request context.
**What to look for:** `createAuthedRoute()` and how it wraps every route with the same lifecycle.
**What to trace:** Follow from `src/app/api/partners/route.ts` or `src/app/api/deals/[dealId]/transition/route.ts` into this file, then into `src/lib/auth/session.ts`.
**What a junior would likely miss:** Central wrappers are not “extra abstraction” when they remove duplicated security logic.
**Goal:** predict the response when a Prisma unique-constraint error escapes a service. **Check:** `500 INTERNAL_SERVER_ERROR` with the generic message, because `normalizeError()` only special-cases `AppError` and `ZodError` (`src/lib/errors.ts:44-54`) and nothing logs the original.

## Step 6 — `src/lib/validation/dealSchemas.ts`
**Why read this:** It shows the intended validation boundary for non-trivial workflows.
**What to look for:** `createDealSchema` versus `dealTransitionSchema`, especially the refinement requiring a rejection reason.
**What to trace:** `src/app/api/deals/route.ts` and `src/app/api/deals/[dealId]/transition/route.ts` both parse through this file before reaching the service layer.
**What a junior would likely miss:** Conditional validation is part of the API contract, not a convenience for the UI.
**Goal:** find a cross-field rule the schemas do not enforce. **Check:** e.g. `plannedEndDate` vs `plannedStartDate` (`src/lib/validation/mdfSchemas.ts:13-14`) or `expiresAt` vs `achievedAt` (`src/lib/validation/certificationSchemas.ts:14-15`). Not run: needs `zod`.

## Step 7 — `src/domain/dealRegistration.ts`
**Why read this:** This is the pure workflow rule layer for deal transitions.
**What to look for:** `allowedTransitions` and `assertDealTransitionAllowed()`.
**What to trace:** `src/services/dealRegistrationService.ts` calls it before any status update; `tests/services/dealRegistrationDomain.test.ts` protects it.
**What a junior would likely miss:** Business workflow rules belong in a reusable module, not inline in the route or repository.
**Goal:** explain why the rejection permission depends on the current status. **Check:** you quote `src/domain/dealRegistration.ts:47` and say who rejects at each stage (sales at `SUBMITTED`, channel at `SALES_APPROVED`).

## Step 8 — `src/repositories/dealRepository.ts`
**Why read this:** It shows how the project wants Prisma queries to look.
**What to look for:** `findVisibleById()` scopes the query itself, and `createApproval()` keeps approval history append-only.
**What to trace:** `src/services/dealRegistrationService.ts` calls every function here; `src/lib/auth/visibility.ts` provides its filters.
**What a junior would likely miss:** A repository method that loads by ID without visibility filters is a security bug even if only “trusted” services call it.
**Goal:** spot the method in this file that is *not* conditional on the current status. **Check:** `updateStatus()` updates `where: { id: input.dealId }` only (`src/repositories/dealRepository.ts:133-134`), which is the root of finding F3 (concurrent transitions both succeed).

## Step 9 — `src/services/dealRegistrationService.ts`
**Why read this:** This is the best example of the project’s service-layer style.
**What to look for:** `createDeal()` versus `transitionDeal()`, transaction ownership, audit logging, and job enqueueing.
**What to trace:** It is called by `src/app/api/deals/route.ts` and `src/app/api/deals/[dealId]/transition/route.ts`, and it calls `src/domain/dealRegistration.ts`, `src/repositories/dealRepository.ts`, `src/repositories/backgroundJobRepository.ts`, and `src/lib/audit/auditLogger.ts`.
**What a junior would likely miss:** The transaction boundary is the architecture here; moving pieces out of it creates inconsistent state.
**Goal:** find what is *outside* the transaction in `transitionDeal()`. **Check:** the read at `src/services/dealRegistrationService.ts:91` and the domain check at `:97`; the transaction starts at `:99`. Explain why that makes the check racy.

## Step 10 — `src/services/mdfService.ts`
**Why read this:** It mirrors the deal service but with finance-specific approval and reimbursement behavior.
**What to look for:** `decideRequest()` versus `reimburseRequest()` and the approved-amount guard.
**What to trace:** It is called by `src/app/api/mdf-requests/**/route.ts` and calls `src/domain/mdfRequest.ts`, `src/repositories/mdfRepository.ts`, `src/repositories/backgroundJobRepository.ts`, and `src/lib/audit/auditLogger.ts`.
**What a junior would likely miss:** Approval and payment are separate business events and should remain separate writes.
**Goal:** find the comment in this file that the code contradicts. **Check:** `src/services/mdfService.ts:184` says the approved-amount check belongs inside the transaction; the check is at `:136`, the transaction opens at `:140` (finding F4). Also note `decideRequest()` enqueues no job.

## Step 11 — `src/repositories/reportingRepository.ts`
**Why read this:** It shows how reporting inputs are assembled without turning pages into data processors.
**What to look for:** `listPartnerMetricInputs()` and the date-bounded reimbursement filter.
**What to trace:** `src/services/reportingService.ts` calls it for both live reads and snapshot refreshes.
**What a junior would likely miss:** Reporting queries still need correctness boundaries, especially around time windows.
**Goal:** explain what happens to the leaderboard when an approved deal is closed as won. **Check:** it stops counting, because the deal filter is `status: "APPROVED"` (`src/repositories/reportingRepository.ts:42`) rather than "was approved in this window" (finding F5).

## Step 12 — `src/services/reportingService.ts`
**Why read this:** It demonstrates live computation versus async snapshot persistence in one place.
**What to look for:** `getLeaderboard()`, `refreshLeaderboardSnapshot()`, and the fact that snapshot refresh is idempotent.
**What to trace:** `src/app/api/reports/leaderboard/route.ts` and `src/services/backgroundJobService.ts` both depend on it.
**What a junior would likely miss:** “Reporting” is still core backend logic and deserves service-level ownership.
**Goal:** compute the seeded `2026-Q2` score for Acme by hand. **Check:** 34.5 (`1*15 + 145000/10000 + 0 + 1*5`, formula at `src/services/reportingService.ts:18-23`). Ran: the scratch test reproduced 34.5 with the copied row-shaping code.

## Step 13 — `src/services/backgroundJobService.ts`
**Why read this:** It is the async workflow entry point.
**What to look for:** `processDueJobs()`, per-job status handling, and failure capture.
**What to trace:** `src/app/api/jobs/process/route.ts` calls it, and it calls `src/repositories/backgroundJobRepository.ts` plus `src/services/reportingService.ts`.
**What a junior would likely miss:** Async work still needs structured outcomes and state transitions, not just a `for` loop over tasks.
**Goal:** list what can leave a job stuck. **Check:** a crash between `markRunning` (`src/services/backgroundJobService.ts:17`) and `markSucceeded`/`markFailed` leaves it `RUNNING`; nothing re-queues `RUNNING` or `FAILED` jobs (`listDueJobs` only selects `QUEUED`, `src/repositories/backgroundJobRepository.ts:27`).

## Step 14 — `src/hooks/useDeals.ts`
**Why read this:** It shows how the UI is kept thin and aligned with the backend routes.
**What to look for:** `createDeal` and `transitionDeal` mutations invalidating the right queries.
**What to trace:** `src/app/(dashboard)/deals/page.tsx` calls this hook, which hits `src/app/api/deals/route.ts` and `src/app/api/deals/[dealId]/transition/route.ts`.
**What a junior would likely miss:** Frontend hooks should model API operations, not duplicate business rules.
**Goal:** say which user every hook acts as. **Check:** `demo-channel-manager`, because `apiFetch` sends no `x-demo-user-id` (`src/lib/query/apiClient.ts:8-14`) and the session falls back at `src/lib/auth/session.ts:14`.

## Step 15 — `src/app/(dashboard)/deals/page.tsx`
**Why read this:** It is the end-user surface for the most important workflow in the project.
**What to look for:** The page only collects input and calls mutations; it does not decide which transitions are valid.
**What to trace:** It calls `src/hooks/useDeals.ts`, which calls the REST routes, which call the service layer.
**What a junior would likely miss:** UI convenience buttons are not the source of truth for workflow rules.
**Goal:** list which buttons on this page fail for the default user. **Check:** "Submit" (needs `deal:submit`) and "Sales approve"/"Reject" on a `SUBMITTED` deal (need `deal:approve_sales`). `DealBoard` shows every legal next action regardless of role (`src/components/deals/DealBoard.tsx:1-18`), and the page never displays `transitionDeal.error`.

## Step 16 — `src/lib/errors.ts`
**Why read this:** It is the whole error vocabulary of the API in 54 lines.
**What to look for:** five `AppError` subclasses (`:14-42`) and `normalizeError()` (`:44-54`).
**What to trace:** every `throw new ...Error` in `src/domain`, `src/services`, and `src/lib/auth` ends up here via `src/lib/http/route-handlers.ts:43`.
**What a junior would likely miss:** the catch-all branch hides Prisma errors as 500s with no log.
**Goal:** list which status codes the API can return. **Check:** 200/201 from handlers, plus 400, 401, 403, 404, 409, 500 from this file, and nothing else.

## Step 17 — `src/lib/time.ts`
**Why read this:** It is the only pure utility, and both reporting and jobs depend on it.
**What to look for:** UTC getters (`:8-10`) and exclusive end bounds (`:19-20`).
**What to trace:** `currentQuarterLabel` is used by `src/app/api/reports/leaderboard/route.ts:14`, `src/services/dealRegistrationService.ts:142`, `src/services/mdfService.ts:161`, and `src/services/backgroundJobService.ts:27`; `getQuarterBounds` by `src/services/reportingService.ts:27`.
**What a junior would likely miss:** the parser trusts its input.
**Goal:** predict `getQuarterBounds("2026-Q5").start`. **Check:** `2027-01-01T00:00:00.000Z`. Ran: asserted in the scratch test along with `"2026-Q0"`, `"2026-Q"`, and `"2026"` (`Invalid Date`).

## Step 18 — `src/services/certificationService.ts`
**Why read this:** It shows service reuse for authorization.
**What to look for:** `assertPermission(session, "certification:manage")` (`:29`), then `partnerService.getPartner(session, partnerId)` (`:30`) as a visibility check before the write.
**What to trace:** the only caller is `src/app/api/partners/[partnerId]/certifications/route.ts:17`; no UI calls that route (grep for `certifications` in `src/hooks` returns nothing).
**What a junior would likely miss:** recording a certification does not enqueue a leaderboard refresh, even though certifications are worth 5 points each (`src/services/reportingService.ts:22`).
**Goal:** list every side effect of recording a certification. **Check:** one `CertificationRecord` row and one `certification.recorded` audit row, both in one transaction (`:32-61`); no job.

## Step 19 — `prisma/seed.ts`
**Why read this:** it is the only source of demo users, so it defines what `x-demo-user-id` values work.
**What to look for:** the seven user IDs (`:61-109`) and the fact that the seed deletes all rows first (`:6-17`).
**What to trace:** `demo-channel-manager` here is the hard-coded default in `src/lib/auth/session.ts:11`.
**What a junior would likely miss:** the seeded `PartnerAgreement.commercialTerms` shape (`{ rebateModel }`, `:48`) differs from what onboarding writes (`{ programTier }`, `src/repositories/partnerRepository.ts:97-99`).
**Goal:** pick the header value that lets you exercise "Sales approve". **Check:** `demo-sales-rep` (`:76`), or `demo-platform-admin` (`:64`).

## Capstone ladder

1. **Junior:** trace "Channel approve" from button to database and list each file:line. **Check:** compare against `docs/learning/flow-traces.md`.
2. **Mid:** reproduce finding F7 (unvalidated quarter) on paper, then write the route-level fix. **Check:** your regex rejects `2026-Q5`, `2026-Q`, and `2026`, and accepts `2026-Q1`.
3. **Senior:** pick two of F3, F5, F6, F9 and write the fix plus the test that would have caught each. **Check:** each test fails on the current code for a reason you can name by line number.

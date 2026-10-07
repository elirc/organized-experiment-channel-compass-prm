# Testing Rationale

These tests are intentionally small, but each one protects a class of production bug that would be painful in a real partner platform.

**Counted:** 4 test files under `tests/`, each with exactly one `it(...)` (grep `^\s*it(` returns one per file), so the suite is **4 tests**. They run under Vitest (`package.json:9`, `"test": "vitest run"`) with the `@` alias pointing at `src/` (`vitest.config.ts:8-12`). **They were not run for these docs**: no `node_modules/` exists and nothing was installed. All four ultimately import `zod`: the schema test imports the schema file directly, and the other three reach `@/lib/errors` (which imports `zod` at `src/lib/errors.ts:1`) through the domain module, the visibility helper, or the route wrapper. The auth test additionally needs `next/server` (`src/lib/http/route-handlers.ts:7`).

One naming note: `tests/repositories/visibility.test.ts` lives under `repositories/` but tests `src/lib/auth/visibility.ts`, a pure helper, not a repository. It never touches Prisma.

## `tests/auth/createAuthedRoute.test.ts` — rejects a protected endpoint when the acting role lacks the required permission
This is worth a test because `src/lib/http/route-handlers.ts` is the shared gateway for every protected route. If that wrapper stops enforcing `assertPermission()` correctly, the failure is systemic, not local to one endpoint.

The specific production failure being guarded against is privilege escalation on operational or finance endpoints such as `src/app/api/jobs/process/route.ts`. A role-matrix edit or wrapper refactor could quietly let the wrong role run admin workflows.

A more thorough production suite would also test:
- authenticated success for an allowed role
- unauthenticated failure when `getRequestSession()` cannot resolve a user
- one or two real routes end to end, not just the shared wrapper

## `tests/validation/dealSchemas.test.ts` — rejects a negative ARR value at the validation boundary
This is worth a test because money-like inputs become trusted by approval workflows and reporting once they cross the API boundary. `src/lib/validation/dealSchemas.ts` is the first place bad numeric input can be stopped cheaply.

The production failure being guarded against is corrupted pipeline data. A malformed integration or broken frontend could create negative ARR values, and downstream code in `src/services/dealRegistrationService.ts` would otherwise treat them as legitimate.

A more thorough production suite would also test:
- invalid close-date formats
- overly long notes
- rejection payloads missing `rejectionReason`

## `tests/services/dealRegistrationDomain.test.ts` — blocks an invalid jump from draft straight to approved
This is worth a test because `src/domain/dealRegistration.ts` is the pure workflow gate for the most important multi-actor process in the app. If this file becomes permissive, every route or job that reuses it inherits the bug.

The production failure being guarded against is approval bypass. A shortcut from `DRAFT` to `APPROVED` would destroy the meaning of the sales and channel review stages and make the audit history misleading.

A more thorough production suite would also test:
- valid happy-path transitions for each role
- forbidden transitions for the wrong role at the same current status
- service-level transaction behavior around approval-history writes

## `tests/repositories/visibility.test.ts` — scopes partner users to only their own `partnerOrgId`
This is worth a test because `src/lib/auth/visibility.ts` is the shared source for partner data isolation in `src/repositories/dealRepository.ts` and `src/repositories/mdfRepository.ts`. A regression here is a cross-account data leak, not just a UI bug.

The production failure being guarded against is partner portal overexposure. If a partner session stops emitting the right filter, repositories can start returning other partners’ deal and MDF data even while role checks still “look correct.”

A more thorough production suite would also test:
- repository calls with seeded database data to prove cross-partner rows are not returned
- partner create flows rejecting tampered `partnerOrgId` payloads in `src/services/dealRegistrationService.ts` and `src/services/mdfService.ts`
- future tenant-aware filters if the app is later extended to full multi-tenancy

## What each Vitest test actually exercises (by line)

| Test | Code under test | Lines that would have to break for it to fail |
| --- | --- | --- |
| `tests/auth/createAuthedRoute.test.ts:14-36` | `createAuthedRoute` with a mocked session | `src/lib/http/route-handlers.ts:36-38` (permission check), `src/lib/auth/permissions.ts:52-60` (FINANCE_MANAGER has `jobs:process`, SALES_REP at `:43-51` does not), `src/lib/errors.ts:20-24` (403/`FORBIDDEN`) |
| `tests/validation/dealSchemas.test.ts:6-17` | `createDealSchema` | `src/lib/validation/dealSchemas.ts:14` (`.positive()`) |
| `tests/services/dealRegistrationDomain.test.ts:6-22` | `assertDealTransitionAllowed` | `src/domain/dealRegistration.ts:13,27-29` and the exact message at `:28` |
| `tests/repositories/visibility.test.ts:6-18` | `buildOwnedRecordVisibilityFilter` | `src/lib/auth/visibility.ts:28-35` for a partner role |

Observations from reading them:

- The auth test mocks `getRequestSession` (`tests/auth/createAuthedRoute.test.ts:5-7`) and imports the wrapper dynamically *after* the mock (`:25`), which is the correct order for `vi.mock` with a module-level mock function.
- The domain test checks the 409 path only. No test exercises the *permission* half of `assertDealTransitionAllowed`, which is where the subtle rule lives (rejection permission depends on the current status, `src/domain/dealRegistration.ts:47`).
- The validation test asserts only `toThrow()`, so it would still pass if the schema threw for a different reason (for example, if `closeDate` coercion broke). Asserting on the issue path (`projectedArr`) would make it precise.
- No test touches a service, a repository, Prisma, or a route file. Every finding listed in `docs/architecture/README.md` lives in code that has zero test coverage.

## Dependency-free checks that were actually run

Because the Vitest suite cannot run without installs, a separate scratch harness was used to verify the claims in these docs. It is not part of the repo. Method:

1. A small Node script read the repo files and copied exact line ranges into one TypeScript module: `src/lib/auth/permissions.ts:10-90`, `src/lib/auth/visibility.ts:11-35`, `src/domain/dealRegistration.ts:12-54`, `src/domain/mdfRequest.ts:12-41`, `src/lib/time.ts:7-24`, `src/services/reportingService.ts:12-24` (`computeScore`) and `:30-59` (the row-shaping body of `buildLeaderboardRows`, wrapped in a function), and `src/services/backgroundJobService.ts:22-27` (payload quarter extraction, wrapped). The only substitutions: the two `allowedTransitions` constants were renamed to avoid a name clash, and `ForbiddenError`/`ConflictError` were replaced by stubs with the same status and `code`, because the real `src/lib/errors.ts` imports `zod`.
2. `node --experimental-strip-types --test` (Node 22.16) ran 11 tests. **Result: 11 passed, 0 failed.**

| # | Check | Outcome |
| --- | --- | --- |
| 1 | For every legal deal edge, which of the six roles pass `assertDealTransitionAllowed` | table in `docs/architecture/auth-and-permissions.md` (e.g. only PLATFORM_ADMIN/PARTNER_ADMIN/PARTNER_SELLER can submit) |
| 2 | Edge check precedes role check | illegal edge -> `CONFLICT` even for a role lacking permission; `CLOSED_WON -> CLOSED_WON` -> `CONFLICT` for admin |
| 3 | MDF edges and roles | finance approves and reimburses; `SUBMITTED -> REIMBURSED` is `CONFLICT`; domain still accepts `DRAFT -> SUBMITTED` (unreachable in the app, finding F10) |
| 4 | Default demo user's permissions | `CHANNEL_MANAGER` lacks `deal:submit`, `deal:approve_sales`, `mdf:create`, `mdf:decide`, `mdf:reimburse` (finding F1) |
| 5 | Permission list and role edges | 15 permissions; `PARTNER_SELLER` lacks `reports:view`, `PARTNER_ADMIN` has it |
| 6 | Visibility filters | internal -> `{}`; partner -> own id; null partner -> sentinel; cross-partner ownership -> `FORBIDDEN` |
| 7 | Quarter labels and bounds | UTC boundaries; exclusive end; `2026-Q4` ends `2027-01-01` |
| 8 | Malformed quarter labels | `2026-Q5` -> 2027 Q1, `2026-Q0` and `2026-Q` -> 2025 Q4, `2026` -> `Invalid Date` (finding F7) |
| 9 | Score on seed-shaped data, `2026-Q2` | Acme 34.5, Northstar 0; reimbursing 12,000 adds 4.8 |
| 10 | Tie-break | equal scores sort by partner name |
| 11 | Job payload quarter | uses a string `quarter` if present, else the current quarter; an invalid string like `"garbage"` is passed through unvalidated |

What this harness does **not** prove: anything about Prisma queries (visibility filters actually reaching SQL, transaction rollback, unique-constraint behaviour), Zod schemas, or the HTTP wrapper. Those claims in the docs are from reading only.

## Tests worth adding, ordered by risk

| Priority | Test | Would catch | Needs |
| --- | --- | --- | --- |
| 1 | Two concurrent `transitionDeal` calls on the same deal produce one success and one 409 | F3 | Postgres + Prisma |
| 2 | A partner admin listing deals sees only their partner's rows (seeded with two partners) | visibility filter not wired into a repository | Postgres + Prisma |
| 3 | Leaderboard counts a deal that was approved in the quarter and later closed won | F5 | Postgres + Prisma |
| 4 | `GET /api/reports/leaderboard?quarter=2026-Q5` returns 400 | F7 | Next route + Zod |
| 5 | Permission half of the deal state machine: `CHANNEL_MANAGER` rejecting a `SUBMITTED` deal gets 403 | regression in `src/domain/dealRegistration.ts:47` | Vitest only (pure) |
| 6 | Reimbursing more than `approvedAmount` returns 409 and writes nothing | `src/services/mdfService.ts:136-138` moved or removed | Prisma (or mocked repositories) |
| 7 | Unknown job type is not marked `SUCCEEDED` | latent dispatch gap in `src/services/backgroundJobService.ts:20-32` | mocked repositories |

## Exercises

1. **Junior — Goal:** add test 5 above to `tests/services/dealRegistrationDomain.test.ts`. **Check:** it expects `toThrow("Role CHANNEL_MANAGER cannot perform deal:approve_sales.")`, the exact message built at `src/lib/auth/permissions.ts:84`.
2. **Mid — Goal:** tighten `tests/validation/dealSchemas.test.ts` so it fails only for the ARR reason. **Check:** it uses `safeParse` and asserts `error.flatten().fieldErrors.projectedArr` is defined.
3. **Senior — Goal:** design the concurrency test for F3 without flakiness. **Check:** the test opens two transactions explicitly (or uses `Promise.all` against a real database) and asserts on database state (one approval row), not on timing.

# Domain Model

```mermaid
erDiagram
  User ||--o{ DealRegistration : creates
  User ||--o{ DealRegistration : sales_owner
  User ||--o{ DealRegistration : channel_manager
  User ||--o{ MdfRequest : submits
  User ||--o{ MdfReimbursement : processes
  User ||--o{ AuditLog : acts_in
  PartnerOrg ||--o{ User : has_members
  PartnerOrg ||--o{ PartnerAgreement : signs
  PartnerOrg ||--o{ CertificationRecord : earns
  PartnerOrg ||--o{ DealRegistration : registers
  PartnerOrg ||--o{ MdfRequest : requests
  PartnerOrg ||--o{ LeaderboardSnapshot : ranks_in
  CertificationDefinition ||--o{ CertificationRecord : defines
  DealRegistration ||--o{ DealApproval : collects
  MdfRequest ||--|| MdfReimbursement : reimburses
```

## Entity ownership map

- `User`
  Schema/model file: `prisma/schema.prisma` (`model User`)
  Primary service owner: `src/lib/auth/session.ts` via `getRequestSession()` for request identity and `src/lib/auth/permissions.ts` for role capability mapping.
- `PartnerOrg`
  Schema/model file: `prisma/schema.prisma` (`model PartnerOrg`)
  Primary service owner: `src/services/partnerService.ts` via `listPartners()` and `createPartner()`.
- `PartnerAgreement`
  Schema/model file: `prisma/schema.prisma` (`model PartnerAgreement`)
  Primary service owner: `src/services/partnerService.ts` because onboarding creates the first agreement in the same transaction as the partner.
- `CertificationDefinition`
  Schema/model file: `prisma/schema.prisma` (`model CertificationDefinition`)
  Primary service owner: `src/services/certificationService.ts` indirectly consumes definitions when recording partner certifications.
- `CertificationRecord`
  Schema/model file: `prisma/schema.prisma` (`model CertificationRecord`)
  Primary service owner: `src/services/certificationService.ts` via `recordCertification()`.
- `DealRegistration`
  Schema/model file: `prisma/schema.prisma` (`model DealRegistration`)
  Primary service owner: `src/services/dealRegistrationService.ts` via `createDeal()`, `listDeals()`, and `transitionDeal()`.
- `DealApproval`
  Schema/model file: `prisma/schema.prisma` (`model DealApproval`)
  Primary service owner: `src/services/dealRegistrationService.ts`, which appends approval history during `transitionDeal()`.
- `MdfRequest`
  Schema/model file: `prisma/schema.prisma` (`model MdfRequest`)
  Primary service owner: `src/services/mdfService.ts` via `createRequest()`, `decideRequest()`, and `reimburseRequest()`.
- `MdfReimbursement`
  Schema/model file: `prisma/schema.prisma` (`model MdfReimbursement`)
  Primary service owner: `src/services/mdfService.ts` via `reimburseRequest()`.
- `LeaderboardSnapshot`
  Schema/model file: `prisma/schema.prisma` (`model LeaderboardSnapshot`)
  Primary service owner: `src/services/reportingService.ts` via `refreshLeaderboardSnapshot()`.
- `AuditLog`
  Schema/model file: `prisma/schema.prisma` (`model AuditLog`)
  Primary service owner: `src/lib/audit/auditLogger.ts` via `recordAuditEvent()`.
- `BackgroundJob`
  Schema/model file: `prisma/schema.prisma` (`model BackgroundJob`)
  Primary service owner: `src/services/backgroundJobService.ts` via `processDueJobs()`.

## Relationship notes

- `PartnerOrg` is the core ownership anchor for partner-visible data. Deal and MDF records both carry `partnerOrgId`, which is why `src/lib/auth/visibility.ts` can enforce one scoping rule across multiple repositories.
- `DealApproval` is deliberately separate from `DealRegistration` status fields so reviewers can reconstruct the approval path even after the current status changes.
- `MdfReimbursement` is a one-to-one child of `MdfRequest` so finance cannot accidentally create multiple payouts for the same request.
- `LeaderboardSnapshot` is a derived table, not a source-of-truth table. Live computation still exists in `src/services/reportingService.ts`, and the snapshot exists to support async refresh.

Diagram corrections (checked against `prisma/schema.prisma`): the ER diagram above omits `User ||--o{ DealApproval` (the `actor` relation at `prisma/schema.prisma:164`). `CertificationDefinition` has no owning service: no file under `src/` creates, lists, or reads definitions directly (grep for `certificationDefinition` / `CertificationDefinition` in `src/` returns nothing). They only come from `prisma/seed.ts:111-126` and are reached through `include: { definition: true }` in `src/repositories/certificationRepository.ts:23-25` and `src/repositories/partnerRepository.ts:43-48`.

## Model-by-model reference with line numbers

| Model | Lines in `prisma/schema.prisma` | Uniqueness | Notes worth knowing |
| --- | --- | --- | --- |
| `User` | 66-82 | `email` (`:68`) | `partnerOrgId` is nullable (`:71`): internal users have none. Only five columns are ever selected for a session (`src/repositories/userRepository.ts:14-20`). |
| `PartnerOrg` | 84-99 | `slug` (`:87`) | `agreementStatus` and `portalAccessEnabled` (`:89-90`) duplicate agreement state on the parent and are never enforced (finding F11). |
| `PartnerAgreement` | 101-110 | none | `commercialTerms Json` (`:108`). Onboarding writes `{ programTier }` (`src/repositories/partnerRepository.ts:97-99`); the seed writes `{ rebateModel }` (`prisma/seed.ts:48,56`). The JSON shape is not validated anywhere. |
| `CertificationDefinition` | 112-120 | none | `requiredForTier` and `expiresInMonths` exist but no code reads them. |
| `CertificationRecord` | 122-133 | none | `recordedByUserId` (`:131`) is a plain `String`, **not** a relation, so it is not referentially checked. Nothing prevents `expiresAt < achievedAt`. |
| `DealRegistration` | 135-157 | none | Three relations to `User` (creator, sales rep, channel manager). `projectedArr` is `Decimal(12, 2)` (`:147`). Timestamps `submittedAt`/`approvedAt`/`closedAt` are set by `updateStatus()` (`src/repositories/dealRepository.ts:137-142`). |
| `DealApproval` | 159-169 | none | Append-only by convention: there is no update/delete method for it in `src/repositories/dealRepository.ts`. |
| `MdfRequest` | 171-189 | none | `approvedAmount` is nullable `Decimal` (`:182`), set only on approval (`src/repositories/mdfRepository.ts:112`). |
| `MdfReimbursement` | 191-201 | `requestId` (`:193`) | The unique key is what really prevents a second payout; see "Constraints" below. |
| `LeaderboardSnapshot` | 203-217 | `@@unique([quarter, partnerOrgId])` (`:216`) | Prisma names this compound key `quarter_partnerOrgId`, used by the upsert at `src/repositories/reportingRepository.ts:85-90`. |
| `AuditLog` | 219-229 | none | `entityType`/`entityId` are free strings with no foreign key: polymorphic by design. `actorRole` is stored so the log stays meaningful after a role change. |
| `BackgroundJob` | 231-241 | none | `payload Json`; `availableAt` drives due-ness (`src/repositories/backgroundJobRepository.ts:28-30`). |

There is no `@@index` anywhere in the schema and no `onDelete` rule (grep for both returns nothing). Every list query filters on `partnerOrgId`, `status`, or `quarter`, so a production version would want indexes on those columns. There is also no `prisma/migrations/` directory, so the schema has never been captured as a migration in this repo.

## The two state machines

Deal registration (`src/domain/dealRegistration.ts:12-20`):

```ts
const allowedTransitions: Record<DealStatus, DealStatus[]> = {
  DRAFT: ["SUBMITTED"],
  SUBMITTED: ["SALES_APPROVED", "REJECTED"],
  SALES_APPROVED: ["APPROVED", "REJECTED"],
  APPROVED: ["CLOSED_WON", "CLOSED_LOST"],
  REJECTED: [],
  CLOSED_WON: [],
  CLOSED_LOST: [],
};
```

```mermaid
stateDiagram-v2
  [*] --> DRAFT: createDeal (dealRegistrationService.ts:62)
  DRAFT --> SUBMITTED: deal:submit
  SUBMITTED --> SALES_APPROVED: deal:approve_sales
  SUBMITTED --> REJECTED: deal:approve_sales
  SALES_APPROVED --> APPROVED: deal:approve_channel (enqueues LEADERBOARD_REFRESH)
  SALES_APPROVED --> REJECTED: deal:approve_channel
  APPROVED --> CLOSED_WON: deal:close
  APPROVED --> CLOSED_LOST: deal:close
```

MDF request (`src/domain/mdfRequest.ts:12-18`):

```ts
const allowedTransitions: Record<MdfRequestStatus, MdfRequestStatus[]> = {
  DRAFT: ["SUBMITTED"],
  SUBMITTED: ["APPROVED", "REJECTED"],
  APPROVED: ["REIMBURSED"],
  REJECTED: [],
  REIMBURSED: [],
};
```

```mermaid
stateDiagram-v2
  [*] --> SUBMITTED: createRequest inserts SUBMITTED directly (mdfRepository.ts:93)
  SUBMITTED --> APPROVED: mdf:decide (approvedAmount required)
  SUBMITTED --> REJECTED: mdf:decide (rejectionReason required)
  APPROVED --> REIMBURSED: mdf:reimburse (enqueues LEADERBOARD_REFRESH)
```

`DRAFT` is drawn in the MDF table but is **unreachable** (finding F10): `mdfRepository.createRequest()` writes `status: "SUBMITTED"` and `submittedAt: new Date()` (`src/repositories/mdfRepository.ts:93-94`), and the only callers of `assertMdfTransitionAllowed()` are `decideRequest()` (`src/services/mdfService.ts:96`) and `reimburseRequest()` (`:134`). The domain's `SUBMITTED` branch (`src/domain/mdfRequest.ts:29-32`) is therefore dead code in this app. The scratch test confirms the domain function itself still accepts `DRAFT -> SUBMITTED` for `PARTNER_SELLER`; it is just never called that way.

The two machines also differ in where status is stored: a deal's history is in `DealApproval` rows; an MDF request has **no history table**. Its trail lives only in `AuditLog` (`mdf.created`, `mdf.decided`, `mdf.reimbursed`).

## Constraints the database enforces vs. the code assumes

| Invariant | Enforced by | Strength |
| --- | --- | --- |
| One reimbursement per MDF request | `@unique requestId` (`prisma/schema.prisma:193`) | Strong. Also the only thing that stops two concurrent reimbursements (see finding F3 in `docs/architecture/request-lifecycle.md`). |
| One snapshot row per partner per quarter | `@@unique([quarter, partnerOrgId])` (`:216`) | Strong. Makes refresh idempotent. |
| Partner slug unique | `@unique slug` (`:87`) | Strong, but a duplicate surfaces as a 500, not a 409 (`src/lib/errors.ts:53`). |
| Reimbursement amount <= approved amount | `src/services/mdfService.ts:136-138` | Application only. |
| Deal status only moves along legal edges | `src/domain/dealRegistration.ts:27-29` | Application only, and racy (finding F3). |
| `plannedEndDate >= plannedStartDate`, `expiresAt >= achievedAt`, `renewalDate >= effectiveDate` | nothing | Not enforced anywhere (finding F12). |

## Money and decimals

Money columns are `Decimal(12, 2)`. Prisma returns them as `Decimal` objects, which is why the code wraps them in `Number(...)` before arithmetic: `Number(request.approvedAmount)` in `src/services/mdfService.ts:136`, `Number(deal.projectedArr)` in `src/services/reportingService.ts:33`, and `Number(row.approvedDealArr)` etc. in `src/services/reportingService.ts:75-78`. `Number` is fine for 12-digit amounts with 2 decimals, but sums across many rows are done in floating point (`src/services/reportingService.ts:32-39`), so leaderboard totals can carry floating-point noise; they are written back to a `Decimal(12, 2)` column that rounds them.

## Seed data as a worked example

`prisma/seed.ts` creates 2 partners, 2 agreements, 7 users, 2 certification definitions, 1 certification record, 2 deals, 2 deal approvals, and 1 MDF request (counted from the `createMany`/`create` calls at `:19-204`). For quarter `2026-Q2` (the Reports page default, `src/app/(dashboard)/reports/page.tsx:9`):

- Acme has one `APPROVED` deal with `approvedAt` 2026-04-10 and ARR 145,000 (`prisma/seed.ts:155-167`), one `ACTIVE` certification expiring 2027-01-15 (`:128-138`), and no reimbursed MDF (the seeded request is only `APPROVED`, `:199`).
- Score = `1 * 15 + 145000 / 10000 + 0 / 2500 + 1 * 5 = 34.5` using `computeScore()` (`src/services/reportingService.ts:12-24`). Northstar scores 0.

The scratch test (test 9) ran the copied row-shaping code on exactly those inputs and got 34.5 and 0. Reimbursing the seeded 12,000 approved amount would add `12000 / 2500 = 4.8`, also asserted. (The live query itself needs Prisma and a database: not run.)

## Exercises (junior -> senior)

1. **Goal:** find every column that can hold money.
   **Check:** you list `projectedArr`, `amountRequested`, `approvedAmount`, `MdfReimbursement.amount`, `approvedDealArr`, `reimbursedMdf`, and `score` (all `Decimal(12, 2)`), with schema line numbers.
2. **Goal:** explain why `DealApproval` exists when `DealRegistration` already has `submittedAt`/`approvedAt`/`closedAt`.
   **Check:** you note that the timestamps are overwritten-in-place single values (`src/repositories/dealRepository.ts:137-142`) and record neither actor nor rejection path, while `DealApproval` keeps `actorUserId`, `fromStatus`, `toStatus`, and `note` per step.
3. **Goal:** make MDF `DRAFT` real or remove it.
   **Check:** either create requests as `DRAFT` and add a submit route that calls `assertMdfTransitionAllowed(session, "DRAFT", "SUBMITTED")`, or delete `DRAFT` from the enum, the domain table, and `listMdfRequestsQuerySchema` (`src/lib/validation/mdfSchemas.ts:18`). Either way, no dead branch remains.
4. **Goal (senior):** add the indexes a real deployment needs.
   **Check:** each `@@index` you add is justified by a specific `where`/`orderBy` in a repository file, cited by line.

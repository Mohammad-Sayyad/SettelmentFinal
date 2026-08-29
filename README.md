# AgencySettlement

Production-oriented financial settlement backend for Gaj agencies.

## Architecture

```text
AgencySettlement.API
        |
        v
AgencySettlement.Application
        |
        v
AgencySettlement.Domain

AgencySettlement.Infrastructure
        |
        +----> Application
        +----> Domain
```

Exactly four application layers are used:

- Domain: entities and domain invariants. No EF Core, HTTP or API dependencies.
- Application: CQRS commands/queries, MediatR handlers, repository abstractions and external API abstraction.
- Infrastructure: EF Core/SQL Server, repositories, transaction implementation and the external HTTP adapter.
- API: controllers and centralized exception middleware.

There is intentionally no Service Layer.

## Settlement calculation flow

For one settlement, a request can contain 1, 20, 200 or more `CandidateExamId` values.

```text
CandidateExamIds
      |
      v
External Exam API
      |
      +--> Amount for each CandidateExamId
      |
      v
Validate exact ID set + reject duplicates/invalid amounts
      |
      v
Persist ExternalExamAmounts
      |
      v
GrossAmount = SUM(all CandidateExam amounts)
      |
      +--> Agency Percent snapshot
      +--> Gaj Percent snapshot
      +--> Price configuration snapshot
      |
      v
AgencyAmount = GrossAmount * AgencyPercent / 100
GajAmount    = GrossAmount * GajPercent / 100
      |
      v
Settlement + SettlementItems + ExternalExamAmounts + SettlementHistory
      |
      v
COMMIT
```

The amount used for `GrossAmount` comes from the External Exam API. `Price` is the internal active pricing configuration for the exam combination; it is persisted as part of the settlement snapshot so a later price change cannot change historical results. If the business rule later changes so that `Price.Amount` must override/supplement the external amount, that is a separate explicit rule and should not be silently introduced.

## Important financial guarantees

- `decimal(18,2)` is used for money.
- Rounding is deterministic with `MidpointRounding.AwayFromZero` at 2 decimals.
- `CandidateExamId` uses `long` and is not modeled as a local entity.
- Duplicate CandidateExamIds are rejected.
- The external response must contain exactly the requested CandidateExamIds, once each.
- External API amounts are stored in `ExternalExamAmounts` with `RetrievedAtUtc` and source system.
- `Settlement` stores the applied percentage values and selected price as snapshots.
- `SettlementHistory` stores the effective dates, priority, IDs, percentages, amounts, agency identity snapshot, request inputs and CandidateExam snapshots.
- `SettlementHistory` is database-protected as immutable by trigger.
- `SettlementItems` has a unique `(SettlementId, CandidateExamId)` constraint.
- `Idempotency-Key` is required for calculation requests and has a unique database index.
- A request hash prevents reusing the same idempotency key for a different calculation.

## Repository structure

Every domain class has its own repository contract and implementation file.

Common operations are supplied by `IRepository<TEntity>` / `Repository<TEntity>`; entity-specific queries live only in the corresponding repository.

Examples:

```text
Application/Abstractions/Persistence/Repositories/IPercentRepository.cs
Infrastructure/Persistence/Repositories/PercentRepository.cs

Application/Abstractions/Persistence/Repositories/IPriceRepository.cs
Infrastructure/Persistence/Repositories/PriceRepository.cs

Application/Abstractions/Persistence/Repositories/ISettlementRepository.cs
Infrastructure/Persistence/Repositories/SettlementRepository.cs
```

No generic repository contains business-specific query methods for every entity.

## CQRS

```text
POST /api/settlements/calculate
        |
        v
CalculateSettlementCommand
        |
        v
CalculateSettlementHandler

GET /api/settlements/{id}
        |
        v
GetSettlementByIdQuery
        |
        v
GetSettlementByIdHandler
```

Controllers know only `IMediator`.

## Migrations

The EF Core design-time factory is in Infrastructure and the API project references `Microsoft.EntityFrameworkCore.Design` and `Microsoft.EntityFrameworkCore.Tools` for Package Manager Console usage.

Package Manager Console:

```powershell
Add-Migration InitialCreate -Project AgencySettlement.Infrastructure -StartupProject AgencySettlement.API -OutputDir Persistence/Migrations
Update-Database -Project AgencySettlement.Infrastructure -StartupProject AgencySettlement.API
```

CLI:

```bash
dotnet ef migrations add InitialCreate --project src/AgencySettlement.Infrastructure --startup-project src/AgencySettlement.API --output-dir Persistence/Migrations
dotnet ef database update --project src/AgencySettlement.Infrastructure --startup-project src/AgencySettlement.API
```

The repository also contains `scripts/schema.sql` as a deterministic SQL reference/fallback. It includes the immutable-history trigger.

## External API contract

The real external endpoint was not supplied, so the adapter is intentionally configurable.

Default contract used by the adapter:

```http
POST /api/exams/amounts
Content-Type: application/json

{
  "candidateExamIds": [1001, 1002, 1003]
}
```

Expected response:

```json
[
  { "candidateExamId": 1001, "amount": 5500000.00 },
  { "candidateExamId": 1002, "amount": 5500000.00 },
  { "candidateExamId": 1003, "amount": 5500000.00 }
]
```

Configure `BaseUrl`, `AmountsPath` and `TimeoutSeconds` in appsettings.

## Example request

```http
POST /api/settlements/calculate
Idempotency-Key: 9ee9a1a9-2a15-48ee-a4a6-7b0e7f71c6f1
Content-Type: application/json

{
  "agencyId": 12,
  "stageTypeId": 1,
  "gradeTypeId": 3,
  "majorId": 1,
  "examTypeId": 2,
  "quotaTypeId": 1,
  "yearTypeId": 1405,
  "examPhaseId": 1,
  "examModeId": 2,
  "scheduledDateUtc": "2026-09-15T00:00:00Z",
  "candidateExamIds": [1001, 1002, 1003]
}
```

For example, if 200 CandidateExamIds each have external amounts, all 200 are persisted and their amounts are summed into one `GrossAmount`. The configured Agency/Gaj percentages are then applied to that single gross amount.

Example: 200 CandidateExamIds × 5,500,000 = 1,100,000,000 GrossAmount. With Agency=25% and Gaj=75%, AgencyAmount=275,000,000 and GajAmount=825,000,000. The exact percentages used are the active rows selected at the scheduled date and their IDs/values/effective ranges are copied into the settlement history.

## Notes

`ScheduledDateUtc` is the business date used to resolve active `Price`/`Percent` records. `CalculatedAtUtc` is the immutable execution timestamp stored for audit. Both are kept in the settlement/history records.

The project intentionally does not pretend to know the real External Exam API contract. Only that adapter contract remains configurable until the real endpoint and DTO are supplied.

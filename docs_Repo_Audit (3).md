# Repo Audit: ecc-azure-orchestrator

## 1. Summary
- **Purpose:** Azure Durable Functions orchestration entrypoint to trigger full multi-entity sync (financials, leases, tenants, properties, units) for the Empire Command Center.
- **System:** ECC (Empire Command Center) backend orchestration layer.
- **Tech Stack:** Node.js 20 Azure Functions (Flex) with Durable Functions (`durable-functions`), no other runtime dependencies.

## 2. Deploy & Runtime
### Azure Functions
| Function Folder | Trigger Type | Details |
|-----------------|-------------|---------|
| `syncall` | HTTP Trigger | Methods: GET/POST, route: `syncall`, authLevel: function; initiates orchestration |
| `orchestratorSyncAll` | Orchestration Trigger | Durable orchestrator |
| `act_financials` | Activity Trigger | Financials sync activity |
| `act_lease_tenants` | Activity Trigger | Lease-tenants sync activity |
| `act_leases` | Activity Trigger | Leases sync activity |
| `act_properties` | Activity Trigger | Properties sync activity |
| `act_tenants` | Activity Trigger | Tenants sync activity |
| `act_units` | Activity Trigger | Units sync activity |

- **Function App (from README):** `empirecommandcenter-altus-node-staging`
- **Durable Hub:** `DurableFunctionsHub` (host.json)
- **Exposed Routes:** `GET /api/syncall`, `POST /api/syncall`
- **Other Trigger Types:** None (no timers, queues, etc.)

### GitHub Actions
- `.github` directory exists; no workflow files were found in current retrieved contents.

### Environment / Settings
- No explicit environment variables or settings referenced.
- No `process.env` usage identified.
- No secrets or external service configuration shown.

## 3. Data & Schema
- **Supabase/Postgres:** No evidence of usage (no SQL, no client libs, no env vars).
- **DoorLoop:** No references present.
- **Domain Entities (implied only by activity names):** financials, lease_tenants, leases, properties, tenants, units.
- **ID Format Assumptions:** None observable.

## 4. Freshness
- Latest referenced commit for current files: `9f4e0b0d04fedf288272f7af33f25af2bebc5908`.
- No actual JavaScript implementation files surfaced; only configuration manifests.
- Architectural style appears legacy (orchestration shell) rather than modern Supabase-centric integration.

## 5. Status Recommendation
**Recommended Status:** LEGACY  
**Rationale:** Minimal skeletal function definitions without implementation or integration code; lacks modern data access patterns or environment handling. Preserving as read-only retains naming/context for prior ECC orchestration but active development would require rebuilding from scratch.

## 6. If This Repo Is Archived…
Before archiving, ensure the following knowledge is preserved or migrated:
- **Durable Function Naming Pattern:** `syncall` entry → `orchestratorSyncAll` → activity fan-out (`act_*`) may inform replacement orchestrations.
- **Host Configuration:** `DurableFunctionsHub` hub name if continuity of instance data matters.
- **README Deployment Notes:** Verification steps (202 response with `statusQueryGetUri`) useful for reproducing orchestration behavior elsewhere.
- **Function App Identifier:** `empirecommandcenter-altus-node-staging` for cross-referencing any existing Azure resources or monitoring alerts.

No code logic, external API contracts, or schema files appear here—nothing else needs extraction.

---

*Audit generated solely from files currently visible in the repository; no unstated assumptions about unseen implementation code were added.*
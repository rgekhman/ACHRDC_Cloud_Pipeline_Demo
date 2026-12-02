# Detailed Architecture — ACH / RDC Processing on Azure

## 1. Context

This design targets replacement of a legacy ACH/RDC processing system (VB6/COM objects,
SQL Server mixed with .NET apps, cmd batch scripts) that had grown into an unmaintainable
"quilt" over several years of incremental changes. Scale target: up to 20 million
transactions/day. Scope: the full pipeline, from client ingestion through core-banking
posting and reconciliation.

## 2. Failure modes in the legacy system, and the corresponding fix

### 2.1 Duplicate data in incoming batches

**Symptom:** Duplicate records in client batches caused delays in operations processing —
the same item would be processed more than once, requiring manual reconciliation.

**Fix:** A dedicated dedup/idempotency service sits immediately after format validation.
It computes a hash over `(routing number, account number, amount, trace number, effective
date)` and checks it against a Redis-backed store (Cosmos DB as the durable backing store),
with a TTL matched to the settlement window. Duplicates are rejected *at ingestion*, not
discovered downstream after they've already consumed processing capacity.

### 2.2 Cyber attacks halting processing

**Symptom:** Attacks caused processing halts; recovery required requesting clients
re-send data manually, adding delay and manual coordination overhead.

**Fix, three parts:**
- Because dedup/idempotency is already in place, re-sends are **safe to reprocess
  automatically** — no manual re-send coordination needed.
- **Circuit breakers** (Polly) between pipeline stages contain the blast radius of a
  failure to a single stage rather than cascading.
- **Event Hubs replay** from a known-good offset restores a stage without needing the
  client to resend anything at all.
- **Network segmentation**: the ingest/DMZ tier is isolated from core processing and
  settlement, with rate limiting and anomaly detection on ingest to catch an attack
  pattern before it reaches the core.

### 2.3 RDC posting requiring re-uploads

**Symptom:** Expired SFTP passwords or certificates caused posting failures, which
required re-uploading confirmations — delaying settlement processing for the operations
team.

**Fix:**
- **Centralized secrets management** (Azure Key Vault) for all SFTP credentials and
  certificates.
- **Automated rotation** with expiry alerts fired at 30/14/7 days out, so rotation
  happens before expiry rather than being discovered as a failure.
- **Proactive health-check service** that tests SFTP/cert connectivity on a schedule
  (see "Foundry Routines" below) rather than waiting for a failed transfer.
- **Fallback transport** for RDC confirmation posting if the primary channel is down.

### 2.4 "Quilt" architecture

**Symptom:** VB6/COM objects, SQL Server mixed with .NET apps, and cmd batch scripts,
with poor error handling and no dashboards — hard to extend, hard to diagnose.

**Fix:**
- Retire VB6/COM entirely.
- Replace cmd scripts with .NET Core worker services, orchestrated as Azure Container
  Apps Jobs (or AKS CronJobs/Deployments if more control over scheduling/scaling is
  needed).
- **Structured logging** with correlation IDs, centralized in Application Insights /
  Log Analytics.
- **Real-time dashboard**: processing status, dedup rejects, cert expiry countdown,
  batch cutoff countdown, error rates per stage.
- **Consistent error handling**: Polly retries at the call level, Event Hubs
  dead-letter handling at the message level.

## 3. Pipeline stages

```
Ingest → Format validation (NACHA / X9.37) → Dedup check → Risk/fraud screening →
Batching by settlement window → Submission to ACH operator / RDC clearing →
Confirmation/return handling (async, via trace number) → Posting/reconciliation to
core banking
```

Observability spans every stage rather than sitting only at the end.

## 4. Azure service mapping

| Concern | Service | Notes |
|---|---|---|
| Durable, replayable message backbone | Azure Event Hubs | Kafka-equivalent; supports replay-from-offset for recovery |
| Dedup/idempotency store | Azure Cache for Redis + Cosmos DB | Redis for hot-path lookups, Cosmos DB as durable backing store |
| Secrets & certificates | Azure Key Vault | Automated rotation, Event Grid-triggered expiry alerts |
| Worker orchestration | Azure Container Apps Jobs / AKS | Replaces cmd scripts and VB6/COM services |
| Resilience | Polly (in-process) + Event Hubs consumer groups | Circuit breakers, retries, replay |
| Observability | Application Insights, Log Analytics | Structured logs, correlation IDs, dashboards |
| Risk/fraud reasoning | Azure AI Foundry Agent Service | Tool-calling agent over masked transaction views |
| Ops triage | Azure AI Foundry Agent Service (ops copilot) | Natural-language queries over the same telemetry |
| Scheduled health checks | Azure AI Foundry Routines | SFTP/cert connectivity checks on a schedule |
| Network isolation | Azure Virtual Network, NSGs | DMZ/ingest isolated from core processing and settlement |

## 5. Role of Azure AI Foundry

Azure AI Foundry (Microsoft Foundry) is an agent and model runtime — it is layered
**on top of** the deterministic backbone above, not a replacement for any part of it.
Three uses fit this pipeline:

1. **Risk/fraud screening agent** — reasons over velocity checks, anomaly correlation
   (e.g., a spike in dedup rejects coinciding with a cert-expiry event), and sanctions-list
   checks via tool calls into masked/aggregated data views. It flags and explains; it does
   not authorize settlement — that stays in the deterministic path.
2. **Ops copilot** — sits over Application Insights/Log Analytics and answers
   natural-language incident-triage questions, with cross-incident memory so recurring
   patterns are recognized rather than re-diagnosed from scratch each time.
3. **Scheduled proactive checks** — Foundry Routines run the SFTP/cert health checks on
   a schedule (30/14/7-day expiry windows) instead of a hand-rolled cron job.

**Guardrail:** no raw NACHA/X9.37 records or full account numbers are ever passed into an
agent prompt. Agents receive masked/aggregated data via tool calls, and nothing in the
settlement-authorization path depends on an LLM decision.

## 6. Open questions for a real implementation

- Does the fraud-screening agent need to run in the real-time settlement path (tight
  latency budget) or strictly as an async/out-of-band signal feeding a human review queue?
- Data residency and regulatory requirements (e.g., where Foundry model inference runs)
  for the specific jurisdictions involved.
- Exact SLAs for settlement-window cutoffs, which determine how aggressive the Event
  Hubs consumer scaling and dedup TTL need to be.

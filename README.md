# ACH / RDC Transaction Processing — Azure Reference Architecture

A high-level, Azure-native architecture for a modern ACH (Automated Clearing House) and RDC
(Remote Deposit Capture) processing pipeline — designed to replace a legacy "quilt"
architecture (VB6/COM, mixed SQL Server/.NET, cmd batch scripts) with a durable,
observable, and horizontally-scalable system handling up to **20M transactions/day**.

> **Status:** architecture demo / reference design. This repo documents the design;
> it is not a production system. See [`docs/architecture.md`](docs/architecture.md) for
> the full write-up and [`infra/`](infra) for illustrative Bicep stubs of the core resources.

## Why this redesign

The legacy system this replaces had four recurring failure modes:

| Pain point | Root cause |
|---|---|
| Duplicate data in incoming batches delaying ops processing | No idempotency check at ingestion |
| Cyber attacks halting processing, forcing client re-sends | No safe replay path; re-sends had to be requested manually |
| RDC posting required re-uploads, delaying settlement | SFTP passwords / certs expiring silently |
| Hard to diagnose, hard to extend | VB6/COM + SQL Server + cmd scripts, poor error handling, no dashboards |

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Ingest["Ingest Zone (DMZ)"]
        A[Client SFTP / API Gateway] --> B[Format Validation\nNACHA / X9.37]
    end

    B --> C{Dedup / Idempotency\nCheck}
    C -- duplicate --> R1[(Reject + Log)]
    C -- new --> D[Risk / Fraud Screening\nAzure AI Foundry Agent]

    D -- flagged --> R2[(Hold for Review)]
    D -- clear --> E[Batching by\nSettlement Window]

    E --> F[Submission to\nACH Operator / RDC Clearing]
    F --> G[Confirmation / Return Handling\nasync via trace number]
    G --> H[Posting & Reconciliation\nto Core Banking]

    subgraph Backbone["Event Backbone"]
        EH[(Azure Event Hubs)]
    end
    A -.-> EH
    B -.-> EH
    C -.-> EH
    D -.-> EH
    E -.-> EH
    F -.-> EH
    G -.-> EH
    H -.-> EH

    EH -.-> OBS[Observability & Dashboard\nApp Insights + Foundry Ops Agent]
    EH -.-> SEC[Secrets & Cert Health\nAzure Key Vault + Health-check Service]
```

## Service mapping

| Pipeline stage | Azure service | Why |
|---|---|---|
| Message backbone | **Azure Event Hubs** | Durable, replayable log at 20M/day scale, multiple downstream consumers |
| Dedup / idempotency store | **Azure Cache for Redis** + **Cosmos DB** | Hash key (routing + account + amount + trace number + effective date), TTL matched to settlement window |
| Risk / fraud screening | **Azure AI Foundry Agent Service** | Agent with tool-calling over masked transaction views; flags/explains, never auto-authorizes settlement |
| Worker/orchestration | **Azure Container Apps Jobs** / AKS | Replaces VB6/COM + cmd scripts with .NET Core worker services |
| Secrets & cert rotation | **Azure Key Vault** + Event Grid | Automated rotation, 30/14/7-day expiry alerts, proactive SFTP/cert health checks |
| Resilience | **Polly** (circuit breakers/retries) + Event Hubs replay | Safe automatic reprocessing of client re-sends instead of manual resend requests |
| Observability | **App Insights / Log Analytics** + **Foundry ops-copilot agent** | Structured logs with correlation IDs; natural-language root-cause triage over the same telemetry |
| Network isolation | VNet segmentation | Ingest/DMZ isolated from core processing/settlement |

## Pipeline stages

1. **Ingest** — SFTP/API intake, isolated in a DMZ-segmented subnet with rate limiting
2. **Format validation** — NACHA (ACH) / X9.37 (RDC image) parsing and schema checks
3. **Dedup check** — hash-based idempotency lookup; duplicates rejected at the edge, not downstream
4. **Risk/fraud screening** — AI agent reasons over velocity, anomaly, and correlation signals (e.g., dedup-reject spikes coinciding with a cert-expiry event)
5. **Batching** — grouped by settlement window / cutoff
6. **Submission** — to ACH operator or RDC clearing house
7. **Confirmation/return handling** — asynchronous, correlated by trace number
8. **Posting & reconciliation** — to core banking ledger
9. **Observability** — runs alongside every stage: dedup rejects, cert-expiry countdown, batch cutoff timing, per-stage error rates

## Where AI Foundry fits (and where it doesn't)

Azure AI Foundry is an **agent/model runtime**, not a data pipeline. It sits *on top of*
the deterministic backbone above, for the stages that benefit from reasoning rather than
fixed rules:

- **Fraud/risk agent** — tool-calling access to structured, masked views only (no raw
  NACHA/X9.37 records or full account numbers in prompts); flags and explains, the
  deterministic engine still authorizes settlement.
- **Ops copilot** — natural-language queries over App Insights/Log Analytics telemetry
  for incident triage ("why did settlement slip at 3pm").
- **Scheduled health checks** — Foundry Routines for proactive cert/SFTP expiry checks.
- **Cross-incident memory** — Foundry Agent Service memory so triage carries context
  across recurring incident patterns.

Everything that must be deterministic and auditable — dedup, batching, submission,
posting/reconciliation — stays in the Event Hubs/Container Apps backbone, outside the LLM path.

## Repo structure

```
.
├── README.md              — this file
├── docs/
│   └── architecture.md    — detailed design notes, failure-mode → fix mapping
├── diagrams/
│   └── architecture.mmd   — Mermaid source for the diagram above
└── infra/
    └── main.bicep         — illustrative Bicep stub for the core Azure resources
```

## License

MIT — see [LICENSE](LICENSE). This is a reference/demo design, not production-audited code.

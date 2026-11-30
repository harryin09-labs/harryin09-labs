# Project architecture atlas

These conceptual diagrams summarize documented project designs, not live deployment topology or runtime verification.

## Oracle A1 Always Free Provisioner

```mermaid
flowchart LR
 A[Read-only audit] --> B[Dry run]
 B --> C{Explicit approval}
 C -->|Yes| D[OCI launch request]
 D --> E[Verify result]
 D -->|Confirmed capacity shortage| F[Bounded retry]
 F --> D
```

## n8n Workflow Ranker

```mermaid
flowchart LR
 A[Template discovery] --> B[Analysis]
 B --> C[Scoring and deduplication]
 C --> D[Ranked results]
 D --> E[Dashboard and API]
```

[Existing dashboard demonstration](https://github.com/harryin09-labs/n8n-workflow-ranker/blob/main/docs/dashboard_demo.gif)

## OpenRouter Free Model Monitor

```mermaid
flowchart LR
 A[Public model catalog] --> B[Validate prices]
 B --> C[Compare snapshots]
 C --> D[History]
 C --> E[Telegram report]
```

## Oracle Coolify WordPress Operations

```mermaid
flowchart TD
 A[Environment audit] --> B[Approval gate]
 B --> C[Deployment or recovery]
 C --> D[HTTPS and access verification]
 C --> E[Encrypted backup]
 D --> F[Acceptance report]
 E --> F
```

[Return to profile](../README.md)

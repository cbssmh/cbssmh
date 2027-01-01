# Hi, I'm Minhyeok Seo 👋

> **Cloud & Platform Engineering · Reliable backend systems**

I build and verify reliability across three connected layers:

```text
Backend Reliability
  → Deployment Reliability
  → Operational Reliability
```

## Featured Engineering Evidence

### 1. Golden Path Deployment Platform

**Risky Kubernetes settings are rejected with a reason** — kind, Kubernetes, Argo CD, Kustomize

- For developers deploying to Kubernetes for the first time
- Admission rules require digest-pinned images, probes, resource limits, and a read-only root filesystem
- `make demo` sends broken changes and shows them being rejected
- A pre-push check (CLI and MCP tool, `check_deployment`) asks the cluster whether a change would be rejected, before you push it
- Runs entirely on a local machine

[Platform](https://github.com/cbssmh/golden-path-deployment-platform) · [GitOps state](https://github.com/cbssmh/golden-path-gitops)

### 2. AI Job Scout

**Paste a job posting and see whether language or visa conditions block you** — Python, FastAPI, Azure Container Apps, GitHub Actions

- Quotes the sentence behind each finding, and says so when it cannot tell
- Fixed rules instead of an AI model, so the same input gives the same answer
- Deploys with short-lived OIDC credentials and managed identity
- Scales to zero when idle

[Repository](https://github.com/cbssmh/ai-job-scout)

### 3. Mini Core Banking

**A transfer API that keeps balances correct and failures traceable** — Java 21, Spring Boot 4, PostgreSQL, Flyway, Testcontainers, Docker Compose, Prometheus, Grafana

- Concurrent requests and retries do not corrupt balances within the tested scenarios
- Idempotency keys, ordered account locking, and database constraints
- Request IDs lead from a response to logs and transfer history
- Metrics and a provisioned Grafana dashboard

[Repository](https://github.com/cbssmh/mini-core-banking)

## Supporting Evidence

- **[Mini ERP MM](https://github.com/cbssmh/mini-erp-mm)** — PR → PO → GR → inventory workflow with row locking and concurrency tests
- **[Mudangyi Shuttle Decision System](https://github.com/cbssmh/mudangyi-shuttle-decision-system)** — campus shuttle backend that says so when information is old or missing
- **[WorldJob Notifier](https://github.com/cbssmh/worldjob-notifier)** — notice monitor with duplicate prevention and failure detection
- **[Hacker News Reading Decision Engine](https://github.com/cbssmh/Hacker-News-Reading-Decision-Engine)** — failure-aware reading-decision pipeline
- **[Google Alerts AI Landscape](https://github.com/cbssmh/google-alerts-ai-landscape)** — deterministic selection and validated AI-assisted synthesis

## Team Experience

**Team Gunchi** — contributed DXF data/training analysis and a parameterized model-training workflow with file-level splits, evaluation, artifact output, and integration into the team retraining path. The broader API, UI, database, deployment, and Cesium system were team context rather than my sole ownership.

## Capability Map

| Capability | Evidence |
|---|---|
| GitOps · admission control · immutable images | Golden Path Deployment Platform |
| Azure deployment · identity · cost control | AI Job Scout |
| Transactions · concurrency · idempotency | Mini Core Banking |
| Workflow/state modeling | Mini ERP MM |
| Stateful automation | WorldJob Notifier |
| Team integration | Team Gunchi |

## Background

- B.S. Candidate in Computer Engineering, Gachon University — Expected Feb 2027
- KATUSA / Unit Supply Specialist (92Y), 2022–2024
- ADsP · TOEIC 845 · OPIc IM2 · TOEIC Speaking IM3/130
- Based in Seoul, South Korea

## Contact

- LinkedIn: https://www.linkedin.com/in/minhyeok-seo
- Email: cbssmh@gmail.com

<sub>These repositories are project-based engineering evidence. They do not claim production banking, enterprise platform ownership, large-scale cloud migration, or professional years of experience.</sub>

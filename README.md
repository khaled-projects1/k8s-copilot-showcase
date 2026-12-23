# K8s Copilot

Diagnose Kubernetes failures faster: scan the cluster, let an LLM
explain the cause, review the fix, apply it safely.

> Alpha version, tested on Minikube. This repository presents the
> project; the source code is private.

## Demo
[Watch the demo video](https://lnkd.in/p/dy32pvdr)

## The problem
Finding why a pod fails often takes longer than fixing it.
K8s Copilot collects the evidence (describe, events, logs), explains
the likely cause and proposes a fix you can review first.

## How it works
```mermaid
flowchart LR
  A[Scan] --> B[Diagnose] --> C[Validate] --> D[Dry run]
  D --> E[Confirm and apply] --> F[Re-scan and audit]
```

## Features
- Detects CrashLoopBackOff, ImagePullBackOff, OOMKilled and more
- AI explanations with fallback across several LLM providers
- Read-only chat agent without access to Secrets
- Monitoring with Prometheus and Grafana, deployed with Helm

## Alerts and notifications
- Scheduled background scans of every registered cluster
- Slack and e-mail alerts on new issues
- Duplicate alerts filtered, with reminders for unresolved issues
- Notification when an issue is solved
- Alerts when a cluster scan fails, and when it is restored

## Multi-cluster access control
- Several registered clusters, each with its own access list
- Email-verified accounts and JWT authentication
- Per-cluster viewer and editor roles
- Administrators manage users and clusters

## Security
- Read-only by default
- Commands checked by an allowlist and a denylist
- Dry run and explicit confirmation before changes
- Audit log with recognized secrets masked (pattern-based)

## Tech stack
Python (FastAPI), React, SQLite, Docker Compose, Helm, Prometheus,
Grafana, pytest (2,000+ tests, 80% coverage enforced in CI)

## Roadmap
- More failure scenarios
- Tests on managed clusters (EKS)

## Contact
Khaled Neji, Junior DevOps / Cloud Engineer
khaledneji25@gmail.com

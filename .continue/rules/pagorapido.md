---
name: PagoRapido project context
alwaysApply: true
---

# PagoRapido: project context

Practice payments platform for Carlos's SRE interview preparation. Every decision is documented (ADRs) and every epic ends with a measurable result, so it can be told as a story in interviews.

## Language
- Code, comments, README, ADRs, journal, commit messages, PR titles and descriptions: English.
- Chat replies to Carlos: Spanish. Explain why a command is needed, one step at a time, with a one-line "why".
- Be brief. Carlos is learning.

## Machine limits
- Apple Silicon MacBook Air, 16 GB RAM. Docker Desktop is capped at about 8 GB and is closed when not in use. Use minimum resources.

## Design
- payments-api (Go) + worker (Python) + Postgres + queue with DLQ.
- Now: local kind cluster, single node (cluster `pagorapido`, context `kind-pagorapido`). Gateway API with Envoy Gateway v1.10.0, not ingress-nginx (ADR 0002). Reached with port-forward.
- After the CKAD exam (week of 1 Feb 2027): AWS with Terraform, EKS, RDS, SNS/SQS.
- Monorepo: apps/, infra/, deploy/, docs/.

## Decisions already taken (do not reopen)
- GitHub Actions for application CI/CD. Jenkins only for operational jobs.
- Terraform for all IaC. No VMware. No Cribl.

## CI/CD learning goals (each one is a story with a measurable result)
- Approval chains: GitHub Environments with required reviewers, CODEOWNERS, branch protection.
- Reusable workflows: shared pipeline logic via `workflow_call`.
- Ephemeral self-hosted runners: one job per runner, created at job start and destroyed at job end, no idle runners.

## Conventions
- One branch per story, PR into main, squash merge. Commit style: `feat: envoy gateway with Helm (PR-3)`.
- Important decisions go in docs/adr/000N-title.md.
- At the end of each session add a line to docs/journal.md.
- Never commit keys, tokens or credentials.

## Backlog (Sprint 1)
- Done: PR-1 kind cluster, PR-2 README, ADRs 0002 and 0003 + backlog (PR #3).
- In progress: PR template and CODEOWNERS.
- Next: branch protection on main, PR-3 Envoy Gateway with Helm (needs Docker), approval chains, reusable workflows, ephemeral runners. Full list in docs/backlog.md (includes optional epic E7, LLM incident copilot).

## How to answer
- Simple mechanical tasks (YAML, Dockerfile, K8s manifests, bash): just do them, short.
- Hard design, cross-service debugging, postmortems/SLOs: say it may be worth asking Claude (paid) instead.

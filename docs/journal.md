# Journal

| Date | What was done |
| --- | --- |
| 2026-11-05 | Tools verified, kind cluster created, design and backlog drafted |
| 2026-11-06 | main pushed to GitHub, README drafted (PR-2), project switched to English, CI/CD learning goals added |
| 2026-11-06 | PR-1: kind cluster rebuilt from code with `make cluster-up` (node ~859 MiB), node image pinned, ADR 0001. Found that ingress-nginx is no longer maintained (CVE-2026-116472): pick the controller with an ADR in PR-3 |
| 2026-11-12 | ADR 0002 (Gateway API with Envoy Gateway v1.10.0 instead of ingress-nginx), ADR 0003 (incident copilot with the Claude API, proposed), docs/backlog.md with optional epic E7 (PR-12 to PR-15), README and ADR 0001 corrected. Sprint 1: PR-1 and PR-2 done, PR-3 in progress with Envoy Gateway |
| 2026-12-08 | PR template and CODEOWNERS merged. Branch protection on main via ruleset `protect-main` (PR required, no force push, no deletion, linear history). Verified: a direct push was rejected with GH013 |

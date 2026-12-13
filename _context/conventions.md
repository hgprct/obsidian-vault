---
type: context
author: me
updated: 2026-12-13
---

# Conventions (tier 1, always loaded)

## Zones
- **My zone** (read-only for agents): `_context/`, `projects/`, `ideas/`, `literature/`, `daily/`, `journal/`, `templates/`.
- **Agent zone**: `agent/` only. Reports in `agent/reports/`, literature digests in `agent/digests/`, proposals and drafts in `agent/inbox/`, action logs in `agent/logs/`.
- An agent that wants to change something in my zone writes a proposal in `agent/inbox/` instead.

## Provenance
Every file an agent writes starts with:
```yaml
author: agent
source: dalia | cloud | desktop
project: <name or none>
date: YYYY-MM-DD
status: unreviewed
```
Only I change `status` (to `accepted` or `rejected`). Unreviewed files appear in `agent/review-queue.base`.

## Handoffs (Desktop → DALIA) and reports (DALIA → Desktop)
- Handoff: `projects/<name>/handoffs/YYYY-MM-DD-topic.md`, from `templates/handoff.md`.
- Report: `agent/reports/YYYY-MM-DD-<project>-topic.md`, from `templates/agent-report.md`.

## Git
- Agents never push, force-push, rebase or rewrite history. Commits to the vault from DALIA touch `agent/` only, done by a script, not by the agent.

## Naming
- Dated notes: `YYYYMMDD - Title.md` in `daily/`; `YYYY-MM-DD.md` in `journal/`.
- Attachments go to `images/`.

## Data and privacy (fill from Phase 0)
- IDRIS charter on Claude Code on DALIA:
- Model-training setting on my account:
- Lab / university policy on unpublished work:
- DALIA persistent paths (results, checkpoints) and purged paths (scratch):

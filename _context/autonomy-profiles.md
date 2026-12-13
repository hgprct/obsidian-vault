---
type: context
author: me
updated: 2026-12-13
---

# Autonomy (tier 1, always loaded)

## Ladder
0 No AI · 1 Sparring partner · 2 Assistant under review · 3 Delegate with spot-checks · 4 Autonomous.
Place a task by: verifiability, learning value, cost of a silent error, frequency.

## Profiles (enforced by permission settings, not by this text)
- **Exploration**: read everything, run code, write to scratch and `agent/`; git read-only.
- **Sweep**: launch jobs only through `launch.sh` (GPU-hour cap); nothing else.
- **Writing**: code read-only; write only the draft being worked on.

## Always
- Write my own take before asking for the AI's.
- No LLM inside an experiment loop: the agent writes the config, Slurm/Optuna runs it.
- Interpretation of results is mine (L0–1).

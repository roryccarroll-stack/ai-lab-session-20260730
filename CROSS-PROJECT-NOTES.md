# Cross-Project Notes

Paperclips is the tightest current focus specifically for agentic-economics
simulation (as of 2026-08-04), currently deferred in favor of a separate,
live NPC-agent build (Project Zomboid — an AI NPC operating in Zomboid's
survival loop: looting, crafting, combat, emergent inter-human cooperation/
economy in multiplayer). The two projects are intentionally not merged —
different problem shapes (Zomboid = single embodied agent in a rich,
already-built survival sim; Paperclips = a from-scratch multi-agent economy
engine) — but findings cross-pollinate, and future Paperclips work is
expected to happen from the `ai_lab` session frame, same as this plan was
authored in.

**Read when resuming this plan:**
`Desktop/Zomboid/zomboid AI system build/PRIOR-ART-NPC-ECONOMY-SYSTEMS.md`
(local machine path) — survey of NPC decision-architecture prior art across
Guild 2: Renaissance, Cataclysm-DDA, Unknown-Horizons, and vanilla Zomboid's
own FSM, done while investigating the Zomboid build. Two entries there bear
directly on this plan:

- **Track 2's scheduler problem** (round-robin → agents need to act at
  different frequencies, for human-pacing) is the same design problem the
  Zomboid Co-op Embodied-V1 track independently arrived at. Worth checking
  that track's framing before re-solving it here from scratch.
- **Unknown-Horizons' `horizons/ai/aiplayer/`** (`resourcemanager.py`,
  `trademanager.py`, `productionchain.py`, `productionbuilder.py`,
  `goal/productionchaingoal.py`, `strategy/strategymanager.py`) is a full
  open-source AI-opponent production-chain economy — structurally closer to
  Stage 0-8's agent-decision-loop needs than anything currently cited in
  `PLAN.md`. Unread in depth as of this note; worth opening before
  designing further stages.

The `ai_lab` vault's own coverage is strong on LLM-multi-agent-economics/
game-theory (`SRC-011`, `SRC-020`, `SRC-023`, `SRC-018`) but had no coverage
of classical authored-game-AI engineering patterns before the Zomboid-prior-
art thread — `search_vault` from the ai_lab session frame for those IDs plus
`LRN-101` (Zomboid Track 2) for the fuller picture.

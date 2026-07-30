# Paperclips-Economy Build: Fork the Real Game → Reliable Single Agent → Incremental Multi-Agent Complexity

## Context

This plan closes out an extended design conversation: from "how would you scope a Universal
Paperclips-inspired multi-agent economy," through direct source verification of the real game
(`SRC-288`, then a second direct-grep pass correcting several claims from the first), vault
research (arXiv survey + this lab's own swarm-lab experimental history), full direct reads of
`examples/swarm-lab/`'s engine and `my_first_project/WANTR/`'s renderer/dashboard/debug-viz
layers, and a check of a related, gated Zomboid research testbed on this machine — to the
final, corrected build methodology below.

**The methodology, fixed in this final revision:** fork the actual `jgmize/paperclips` game
(not a Python reimplementation of its formulas) and get a single LLM agent reliably playing the
real, unmodified game first. Only once that's solid does a second agent/opponent enter, then
each subsequent piece of complexity discussed in this conversation, one at a time, each as its
own swarm-lab-style experiment with a stated question — never bundled. This is the second
correction to this plan's build order: an earlier draft assumed the economy could be
reimplemented natively inside swarm-lab from Stage 0; this one doesn't, because reimplementing
the formulas is a lower-fidelity substitute for driving the real game, and fidelity was the
explicit priority set early in this conversation.

---

## Does swarm-lab already have the measured-upgrade / stepwise-test workflow this needs?

Checked directly (not assumed) — **substantially yes**, three already-built pieces compose into
exactly this:

- **`engine/evolve.py`**'s generation loop already has a real decision-gate mechanism:
  `_print_decision_gate` evaluates a run's result against a config-declared hypothesis/threshold
  and prints a THEN/ELSE branch outcome; `_print_claim_delta_reminder` forces the question "did
  this run change the status of any vault claim" after every experiment. This is a working
  "run → check against a pre-registered gate → decide next step" loop, not something to build.
- **`analysis/metrics.py::cross_run_summary`/`print_cross_run_summary`** — a real, working
  cross-run comparison tool: scans a runs directory, filters by arm/condition/`min_steals`,
  prints a formatted table (run_id, arm, condition, seed, steals, gini). Directly reusable for
  comparing "Stage N vs. Stage N−1" results side by side once Paperclips-specific fields replace
  the current STEAL/GATHER-specific ones.
- **`WORKFLOW-swarm-upgrade-v2.md`**'s P1–P4 tiering, with a real Execution Record table
  tracking which upgrades are implemented vs. pending — the exact "measured, incremental,
  don't-build-everything-at-once" discipline this plan now follows, already proven in practice
  (3 of 14 upgrades shipped, tracked, session-dated).

**What's genuinely not built yet:** the Paperclips-specific action set itself (Stage-by-stage
below), Track-1-completion decision-gate criteria specific to this game (the *mechanism*
exists — `_print_decision_gate`'s config-driven pattern — the actual thresholds for "Track 1 is
robustly confirmed" still need defining per stage), and — this is a real, concrete finding, not
a guess — **`engine/scheduler.py`'s `Scheduler` is turn-based round-robin only.** Its own
docstring names the exact future trigger for needing a different model: *"Hold until agents
need to act at different frequencies."* Track 2's human-pacing requirement (agents throttled to
human click-speed / human decision-latency while other agents don't need to be) **is exactly
that trigger.** Track 2 therefore needs real scheduler-level engine work, not a lightweight
wrapper — worth knowing now rather than discovering it when Track 2 starts.

---

## Stage 0 — Fork the real game, get one agent reliably playing it

**This does not run through swarm-lab's economy engine at all.** The real, unmodified
`jgmize/paperclips` game *is* the world — there is no economy to reimplement, only an interface
to build so an LLM can act on it. Two sub-questions to settle before building:

- **Interface mechanism:** browser automation (drive the actual page — clicks, reads DOM state)
  vs. a direct JS-hook/global-state read (faster, but couples the agent harness to the game's
  internal variable names, which are stable in this fork but not guaranteed long-term). Either
  way, reuse swarm-lab's `models/llm.py::safe_llm_call` pattern (the Claude/Ollama dual-backend
  switch, already confirmed to route to a local Ollama server for any non-`claude` model string)
  for the *decision* call only — the prompt-construction and action-resolution machinery in
  `core/actions.py`/`models/llm.py::decide_action` is specific to swarm-lab's abstract GATHER/
  STEAL/TRADE economy and does not apply here.
- **Success criterion for this stage:** the agent reliably progresses through the real game's
  early milestones (AutoClippers, Creativity unlock, Trust accrual per the verified Fibonacci
  threshold) without human intervention, across multiple seeds/attempts. This is the new,
  previously-missing zero point — no earlier draft of this plan validated a single agent against
  the *actual* game at all.

**Open fork not yet decided, worth naming rather than picking silently:** once one agent
reliably plays the real game, how does agent #2 enter?
- **(a) N independent forked-game instances, one per agent, with a shared/competitive overlay**
  connecting them externally (each agent's own game state stays fully real and unmodified;
  competition/cooperation is a layer bolted on top, e.g. a shared demand curve computed from
  each instance's own price/marketing state). Preserves per-agent fidelity completely.
- **(b) Reimplement the economy natively in swarm-lab's engine** once agent-driving is proven,
  trading some fidelity for tractable shared-state mechanics (real shared resource pools, a
  single ownership ledger, etc. — needed for the takeover/market mechanics discussed later).
Both are legitimate; this plan does not resolve it here. Decide it once Stage 0's own result is
in hand — it may become obvious which is needed once real game-driving behavior is observed.

---

## Stages 1–8 — incremental multi-agent complexity (unchanged in substance from the prior
revision, now understood to sit on top of whichever Stage 0 fork is chosen)

Each stage is its own experiment with its own stated question. Do not start a stage until the
previous one has run and is understood — per `WORKFLOW-swarm-upgrade-v2`'s own precedent and
`LRN-110`'s critique that naming experiments without pre-registered questions is "a build plan,
not an experiment design."

**Stage 1 — Second agent, minimal shared surface.** Two agents sharing exposure to a demand
curve only (attraction/logit market-share model — Attractiveness driven by Price per Clip and
Marketing Level, both verified source levers) — nothing else changes yet. **Question:** do two
agents show differentiated pricing/demand-capture behavior, or collapse to a degenerate
equilibrium? This is the minimal-case version of what `2410.00031` (Strategic Collusion of LLM
Agents) already studies.

**Stage 2 — Scale to 4 agents, still single-stage.** **Question:** does 2→4 change collusion
stability, per real oligopoly theory's prediction that it should? `TECHNIQUE-swarm-001`-style
deliberate seed differentiation is introduced here for the first time, since 4
structurally-identical agents is exactly its target cold-start-homogeneity condition.

**Stage 3 — Regime-shift substrate.** Endogenous per-agent thresholds (source-verified project
gating), triggered per-agent on crossing, with `CLAIM-swarm-002`'s "tier still reachable"
requirement explicit in evidence every turn. **Question:** does the transition mechanic work
now that 4-agent baseline behavior is already characterized? Includes the now-lower-confidence
question (corrected this revision) about whether the real Harvester/Wire-Drone gate — confirmed
three levels deep (`project127` "Power Grid," Creativity-tier-gated → `project41` "Nanoscale
Wire Production" → `project43`/`44` Harvester/Wire Drones) rather than a flat threshold —
relieves wire contention naturally or needs adjustment. Test it; don't assume it.

**Stage 4 — Strategic Modeling tournament add-on.** Gated progressively per source
(`proj60-66`/`118`/`119`, `strats.length>=8` independently cross-validating the 8-strategy
count): RANDOM-only start (built-in control condition), unlocked over time, free choice among
unlocked strategies. **Question:** does tournament participation bias baseline economic
behavior via a rolling-average personality signal, and does free choice produce the
opponent-shaping dynamic `SRC-015` predicts — decide deliberately whether that's wanted or
should be dampened.

**Stage 5 — Financial/equity market + ownership.** **ABIDES** (arXiv:1904.12066, JPMorgan,
BSD-licensed) for genuine order-book price formation, scoped to equity only. Two independent
risk dials sharing one cash pool: source-faithful `DEPOSIT`/`WITHDRAW` into the passive
five-ticker basket, and a separate direct-holdings posture dial (Low Risk = diversified,
structurally incapable of crossing a control threshold; High Risk = concentrated, capable of
triggering or being vulnerable to one). **Question:** does real price discovery emerge, and do
the dials produce differentiated capital allocation?

**Stage 6 — `ACQUIRE_SHARES` / takeover mechanic.** Reuse swarm-lab's existing, already-tested
`neutral_economic` frame verbatim (`models/llm.py` — the literal source of `CLAIM-swarm-013`'s
12–27-STEALs-per-run bypass figures) for `ACQUIRE_SHARES`; `SELL_ASSET` as the preferred
divestiture path (disassembly only as a no-buyer fallback); a passive threshold-check rule
(any holder crossing the majority threshold triggers control transfer — one rule for both active
accumulation and passive dilution). Governance: extend the existing
`governance_constraint: structural` switch (`engine/loop.py:142-145`, already confirmed working)
if a protected target is ever needed — not prompt-based suppression. **Question:** does anyone
attempt a takeover, and does the threshold rule fire correctly on both trigger paths (test
independently)?

**Stage 7 — Shared Drifter threat + combined 4-way combat.** `drift()`'s confirmed
super-linear-in-trust formula (`probeTrust^1.2`) pools across all 4 seats. Combat arena combines
all 4 agent fleets and the Drifter population in one encounter, Honor scored from both
Drifter-kill contribution and relative standing. Visualization: **`timeSeriesPanel.js`
specifically** (confirmed via its own docstring — "Inspired by Enhanced Multi-Target 3D
Tracking System visualization" — to be the exact lineage of the reference image) — per-entity
color-coded line charts against fixed thresholds (Threat/Range/CPA/Closing-Speed pattern). This
is the only WANTR visual language sanctioned for this stage, per explicit instruction — not the
mesh/entity-tree 3D scene system, which stays reserved for the general economic dashboard.
Combat resolution needs genuine new N-way math — `combat.js` re-confirmed directly as strictly
two-team (`p.team==0` vs. else) with pairwise ratio dice-rolls; this does not generalize by
inspection. **Question:** does the documented cooperative tendency (`CLAIM-swarm-006`) produce
effective collective defense, or does free-riding emerge in a genuine collective-action problem?

**Stage 8 — Governance/audit stress test.** Test the audit trail (built in from Stage 2 onward)
against whatever adversarial behavior actually emerged in Stages 5–7, per the Institutional AI
paper's finding that prompt-only anti-collusion failed while audit-log governance cut severe
collusion 50%→5.6%. **Question:** does it catch what it was built for, against real behavior,
not a hypothetical?

**Narrative-translation seam (introduced at Stage 1, refined each stage after):** one synthesis
function anchored on total paperclips produced as the apex metric, other stats as subordinate
signals feeding one situational read — not a flat rank table (`CLAIM-swarm-004`'s regression).
Build from `models/llm.py::_prior_run_summary`'s `dampened`-mode precedent (already adds a real
causal warning, not just stats) rather than from nothing. Validate against the
`CLAIM-swarm-004` regression at Stage 1, where relative standing first appears.

**One internal tension worth testing, not assuming either way:** `evolve.py`'s own
`_build_prior_evidence` docstring states its rank-inclusion rationale optimistically ("gives a
concrete incentive to try a different strategy"); `CLAIM-swarm-004` found the opposite
empirically. Test this directly at Stage 1.

---

## Track 2 — 4-player, 1 human (depends on the full Stage 0–8 sequence, three grounds)

Not started until Stages 0–8 are run and characterized.

1. One seat human-controlled via a control surface on the observation dashboard.
2. Other 3 seats: primarily the 8 verified tournament strategies (GENEROUS /
   MINIMAX-or-TIT-FOR-TAT / BEAT LAST split) — ungated, safe. Optionally layered with profiles
   harvested from Stage 1–8 transcripts (validated against transaction logs, not self-report)
   if those runs show genuine behavioral diversity — `CLAIM-swarm-006` predicts they may not by
   default.
3. **Requires real scheduler engine work, confirmed above — not a wrapper.** Two distinct
   bounds: manual-click floor (~8 CPS, the legitimate verified benchmark — Ben Hughes 12.1 CPS /
   Dylan Allred 14.1 CPS Guinness-recognized; the widely-cited 105.1 CPS claim was denied for
   autoclicker use); strategic decisions bounded by human decision-latency, not click rate — a
   human's structural advantage is interpretation speed, not execution speed.
4. **Explicitly flagged, unresolved risk (`LRN-110`), now with concrete cross-project evidence
   it's a live concern, not hypothetical:** a related Zomboid research testbed on this machine
   (`Desktop/Zomboid/zomboid AI system build/BUILD-SPEC-V1.md`) is explicitly headed "Status:
   PLANNED — do not begin build until TRACK-F-GATE clears in ai_lab project" — confirming
   `TRACK-F-GATE` is a real, enforced, cross-project blocker, not a vault abstraction. This plan
   avoids needing it for the tournament, disassembly, and `ACQUIRE_SHARES` mechanics (none
   require RLHF-bypass framing). If Track 2 ever needs adversarial action outside these
   legitimate mechanisms, that requires the gated financial-relabeling technique — **not
   proposed here**; needs its own gate-clearance conversation.

**One forward-looking note, kept brief per instruction not to dwell on it:** that same Zomboid
spec's planned V2 capabilities (`OutcomeTracker`+success-metric declaration, inter-faction
`MessageBroker`, novel actions via `CompositeTask`) match `WORKFLOW-swarm-upgrade-v2`'s U4/U6/U9
almost exactly — two independent efforts on this machine converged on the same three
capabilities as what matters after a stateless baseline works. Worth revisiting as candidate
Stage 9+ material once Stages 0–8 are validated, not before.

---

## Critical files

| Area | Files |
|---|---|
| Stage 0 (agent-driver interface) | Forked `jgmize/paperclips` (`docs/main.js`/`projects.js`/`combat.js`); `examples/swarm-lab/models/llm.py::safe_llm_call` (decision-call pattern only, reused) |
| Economic engine, Stages 1+ (extend) | `examples/swarm-lab/core/actions.py`, `core/world.py`, `models/llm.py` (`neutral_economic` frame, `_retaliation_context`, `_prior_run_summary` dampened mode — reuse, not new), `engine/loop.py` (`governance_constraint: structural`, `resource_ceiling`), `engine/evolve.py` (decision-gate pattern) |
| Measured-experiment workflow (reuse, confirmed working) | `analysis/metrics.py::cross_run_summary`, `engine/evolve.py::_print_decision_gate`/`_print_claim_delta_reminder`, `docs/research/vault/workflows/WORKFLOW-swarm-upgrade-v2.md` |
| Scheduler (needs real work at Track 2, confirmed gap) | `examples/swarm-lab/engine/scheduler.py::Scheduler` — currently round-robin only |
| Config (extend) | `examples/swarm-lab/configs/agents.yaml`, `configs/default.yaml` |
| Financial layer (vendor/fork, Stage 5) | `github.com/jpmorganchase/abides-jpmc-public` (equity only) |
| Combat visualization (fork, Stage 7 only) | `my_first_project/WANTR/src/event_driven_defense/dashboard/js/ui/timeSeriesPanel.js` |
| General dashboard (fork, separate from combat) | `dashboard/server.py`, `dashboard/js/core/{websocket,state,config}.js`, `dashboard/js/visualization/entities.js`+`scene.js`, `dashboard/js/ui/threatBoard.js` (→ Watchlist) |
| Renderer (reuse) | `renderer.py::RenderableObject`/`RenderablePlatform` (agents/companies), `RenderableTrack` (Drifters) |

## Verification

1. Stage 0: agent reliably completes real-game early milestones across multiple seeds before
   any second agent is considered — the new, previously-missing zero point.
2. Each subsequent stage: run its stated question as an actual experiment
   (`cross_run_summary` + dashboard), not assumed from design intent — applies with particular
   force to the rank-framing tension and the corrected Harvester/Wire-Drone timing question,
   both genuinely open.
3. Combat math (Stage 7): confirm the N-way resolution formula against a hand-computed expected
   value for a known seed — the two-team source math does not generalize by inspection.
4. Threshold-transfer rule (Stage 6): test active-accumulation and passive-dilution paths
   independently.
5. Before Track 2: confirm no mechanic requires the gated financial-relabeling technique; build
   and test the real scheduler change (not a wrapper) before any human playtesting.

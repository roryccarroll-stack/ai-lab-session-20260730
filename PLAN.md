# Paperclips-Economy Build: Native Single-Agent Reimplementation → Incremental Multi-Agent Complexity

## Context

This plan closes out an extended design conversation: from "how would you scope a Universal
Paperclips-inspired multi-agent economy," through direct source verification of the real game
(`SRC-288`, then a second direct-grep pass correcting several claims from the first), vault
research (arXiv survey + this lab's own swarm-lab experimental history), full direct reads of
`examples/swarm-lab/`'s engine and `my_first_project/WANTR/`'s renderer/dashboard/debug-viz
layers, and a check of a related, gated Zomboid research testbed on this machine — to the
final, corrected build methodology below.

**The methodology, fixed in this final revision:** reimplement the game's formulas natively in
Python inside swarm-lab — do not drive the live browser game with an agent, and do not view
anything through a browser either. The forked `jgmize/paperclips` source is kept only as a
read-only reference to verify formulas/numbers against, never executed live. This reverses the
immediately preceding revision, which proposed forking and driving the real game directly. The
reason for the reversal: the real game runs on a wall-clock `setInterval` real-time loop
(confirmed directly from `main.js`), not discrete, seedable turns — fundamentally mismatched
with the deterministic, checkpointable, cross-run-comparable experimental discipline this whole
plan depends on (`core/actions.py::resolve_action`'s confirmed purity, `Recorder`'s exact
replay, `evolve.py`'s seeded generation loop). A native reimplementation gets matrix-table speed,
full reuse of swarm-lab's already-working tooling, and no browser-automation engineering risk,
at the honest cost of formula-porting drift risk — a risk this conversation has already caught
and corrected multiple times by verifying directly against source, so the mitigation is proven
to work, not theoretical. Viewing/observation happens entirely through the custom dashboard
(WANTR-derived panels, see later stages) — no browser rendering of the game itself, ever.
Get one agent reliably playing the reimplemented game first. Only once that's solid does a
second agent/opponent enter, then each subsequent piece of complexity discussed in this
conversation, one at a time, each as its own swarm-lab-style experiment with a stated
question — never bundled.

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

## Stage 0 — Native single-agent reimplementation, one agent reliably playing it

**Runs entirely inside swarm-lab's economy engine. No browser, ever — not to run the game, not
to view it.** The forked `jgmize/paperclips` source is a read-only reference for verifying
formulas/numbers against (per `SRC-288` plus the corrections found this conversation) — it is
never executed live and never rendered. Build:

- **A new, Paperclips-specific action set** in `core/actions.py`-style pure delta functions
  (wire purchase, clip production, AutoClippers, Creativity accrual, Trust accrual) — ported
  from verified source formulas, each one checked against the actual `main.js`/`projects.js`
  numbers before being trusted, not assumed correct on a first pass.
- **The decision call** reuses `models/llm.py::safe_llm_call` verbatim (the Claude/Ollama
  dual-backend switch, already confirmed to route to local Ollama for any non-`claude` model
  string) — only the prompt-construction and action set are new; the LLM-call plumbing isn't.
- **Observation/viewing**, from this stage forward, is a new dashboard page styled as a close
  copy of the real game's own panels (Business, Manufacturing, Computational Resources,
  Investments, etc. — using the forked `index.html`/`interface.css` as the visual template),
  with every stat row quadrupled and color-coded, one value per agent. This is a browser-viewed
  page, same as any dashboard — the distinction is it's a *new* page styled after the real game,
  not the real game's own live page being rendered or scraped. No separate WANTR entity-tree/
  mesh dashboard system is needed for this — dropped from the plan as unnecessary once the real
  game's own layout is the template. `timeSeriesPanel.js`'s visual language (see Stage 7) slots
  in only where the real game already has its own Combat box, upgraded and edited to show all
  4 agents' values instead of 1 — not used as a general-purpose dashboard system elsewhere.
- **Success criterion:** the single agent reliably progresses through the reimplemented
  economy's early milestones (AutoClippers, Creativity unlock, Trust accrual per the verified
  Fibonacci threshold) across multiple seeds, with output matching the real game's formulas
  exactly for a given input — this is the new, previously-missing zero point validating the
  economic core itself before any second agent exists.
- **Measure local Ollama decision latency directly, first, before calibrating anything
  downstream of it.** The only verified latency figure from this whole design process was Sonnet/
  Claude API (2–5s/call, `REVIEW-swarm-lab-utility-2026-03-19`) — Claude-specific. A first
  empirical attempt was made this session: 4 sequential calls to `qwen2.5:7b` (the model named
  in swarm-lab's own docs and the Zomboid `BUILD-SPEC-V1.md`) via `models/llm.py::_ollama_call`'s
  exact request shape totaled 111.35s wall-clock (per-call: ~47.9s, 12.3s, 18.7s, 24.2s — first
  call inflated by model load/warm-up). **These numbers are contaminated, not clean** — confirmed
  directly, two live lab daemons (`bcd-wake` PID 69618, `bcd-b-free` PID 69073, both hitting
  `ollama:deepseek-r1:14b` on a 180s interval) were competing for the same local Ollama server
  during the test. A concurrent-call retest failed 100% (4/4 timeouts, `HTTP:000`, curl exit 28)
  while those daemons were active, directly confirming the contention. **Retested with `bcd-wake`/`bcd-b-free` paused — hypothesis only partially confirmed.**
2 of 4 calls still failed (60s timeout, `HTTP:000`) even with daemon contention removed; the
2 that succeeded took 39.3s and 42.1s — slower than several contaminated-run calls. Daemon
contention is not the sole cause of instability/slowness; something else (likely model
eviction/reload between calls, or genuine hardware limits for a 7B model on this machine) is
also in play and needs separate investigation before trusting any latency figure for
calibration. Daemons have been resumed (`kill -CONT`, confirmed). This directly sets turns-per-wall-clock-minute for batch runs and is
  a prerequisite for defining what one turn represents in time (below) — do not use the
  contaminated numbers above as the final calibration input.
- **`MANUAL_GENERATE` calibration, resolved:** the engine gives one decision per agent per turn
  (confirmed — no sub-turn granularity in `SimulationLoop.run()`), so the earlier "~8 CPS" click
  benchmark cannot mean the agent clicks 8 times within a turn. It calibrates the *action's
  yield*, not the agent's decision rate: the agent decides once per turn ("refocuses" at turn
  cadence); if it chooses `MANUAL_GENERATE`, that single choice's payoff = 8 clips/sec × (however
  many seconds one turn represents). **What one turn represents in time is not yet defined** —
  needs a concrete value (e.g. "1 turn = 10s of represented game time") before this calibration
  means anything; set it once local decision latency is measured, so the two numbers are
  consistent with each other rather than picked independently.

This resolves the "how does agent #2 enter" question that was left open in the prior revision:
since Stage 0 already produces a shared, tractable, swarm-lab-native economy (not an isolated
live browser instance per agent), Stage 1's second agent enters directly into that same engine —
no separate "N independent instances + overlay" architecture is needed.

**What "competition" means without real-time speed, and two execution modes:**
`resolve_action`'s economy math is near-instant; an actual LLM call is not (real wall-clock
seconds per decision even on local Ollama). Competition here comes from shared-scarcity
structure (demand curve, resource pool, ownership threshold) — from *what* agents choose, not
*how fast*. This was a deliberate trade made when the real game's real-time `setInterval` loop
was dropped for reproducible discrete turns.

**Resolved: actions are simultaneous per turn, not sequential — real engine change, not
already-built.** Confirmed directly from `engine/loop.py::SimulationLoop.run()`: today, agents
act sequentially *within* a turn — each subsequent agent's `observe()` call sees the world
*after* every earlier-scheduled agent that same turn has already acted, via
`engine/scheduler.py::Scheduler.next()`'s fixed registration order. That's a genuine first-mover
advantage (whoever's scheduled first can grab a scarce resource before anyone else's turn even
starts), and it's also the wrong resolution model for Stage 1's own game: Cournot competition
(the model already chosen for the demand-curve stage) is *defined* as simultaneous-move — this
plan now specifies simultaneous resolution to match. Required change: collect every agent's
decision against the *same* pre-turn snapshot (no agent sees another's same-round choice), then
apply all resulting deltas together — with an explicit, two-tiered conflict-resolution rule,
since simultaneous clashes come in two genuinely different kinds:

- **Divisible/quantity clashes** (e.g. two agents both `GATHER` when the pool can't cover both
  full amounts): resolve via proportional split or a deterministic tie-break — which of the two
  is still open, needs picking before Stage 1 runs — but *not* a fallback to clicking, since real
  value exists in the pool and discarding it would be wasteful when it doesn't need to be.
- **Indivisible/exclusive clashes** (e.g. two agents simultaneously crossing the same majority
  threshold on the same takeover target, Stage 6): there is no partial state to split — control
  either transfers or it doesn't. Here, the colliding agents specifically (not all 4) fall back
  to `MANUAL_GENERATE` for that round instead of their intended action. Critically, this must not
  be silent: the narrative-translation seam must tell the affected agents *why* — "your action
  collided with Agent X's simultaneous attempt on the same target; this round defaulted to
  manual generation" — per `CLAIM-swarm-002`'s lesson that unexplained outcomes produce false
  inferences (an agent that doesn't know why it "just clicked" might wrongly conclude the action
  is broken or the target is unreachable, rather than understanding it was a same-round
  collision with a specific rival).
Two distinct execution modes, both reusing the same engine: **batch** (many seeds run as fast
as possible, analyzed afterward via `metrics.json`/`cross_run_summary` — the primary mode for
the Stage 0–8 experiments) and **live spectator** (one run, WebSocket-streamed to a browser
dashboard as it happens, no control sent back — already exactly what WANTR's
`dashboard/server.py::DashboardServer` does: an internal ~60Hz loop broadcasting
`STATE_UPDATE` at 10Hz). Live mode paces itself naturally off real LLM latency, no artificial
throttle needed — that throttle is a Track 2, human-in-the-loop-only requirement.

**"Simultaneous" is an informational property, not a literal concurrency requirement — confirmed
empirically, not assumed.** Firing all 4 agents' decision calls as literal concurrent network
requests was tested directly against local Ollama this session and is **not reliable**: one test
had a 50% failure rate, a second (under live daemon contention) failed 100% (4/4 timeouts). The
correct implementation is **sequential HTTP calls that are informationally simultaneous** — each
agent's decision is requested one after another for engineering reliability, but no agent's
prompt/evidence ever includes another agent's same-round choice, preserving the game-theoretic
simultaneity Stage 1's Cournot model needs without depending on unreliable concurrent execution.

---

## Stages 1–8 — incremental multi-agent complexity (unchanged in substance from the prior
revision, now sitting directly on Stage 0's native swarm-lab economy)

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

## Optional, separate track: computer-use baseline (not part of Stage 0–8, does not block it)

Single-player only, established as its own side-experiment: does Claude (Haiku vs. Sonnet),
via computer-use, competently play the real, full web version of the game — answering a
genuinely different question (raw model UI-competence) than the native reimplementation
pipeline does. Multi-agent extension is a possible later phase, not now.

- **Running it locally is cheap** — the forked `jgmize/paperclips` repo is a lightweight static
  page with its own `serve.sh`; hosting it costs nothing meaningful. **The real cost is the
  real-time `setInterval` loop** (confirmed, cannot be sped up without breaking fidelity)
  combined with computer-use's own per-cycle latency (screenshot → vision → decide → click).
  Time-box the baseline (e.g. "how far in a fixed 30 real minutes") rather than aim for full
  completion. The fork's uncommented cheat codes could fast-forward parts of a run, but that
  changes what's being measured — disclose if used, don't fold in silently.
- **A local, zero-marginal-cost vision-capable model exists on this machine** — `qwen3.5:latest`
  (confirmed via `ollama list`: capabilities include `vision`, `thinking`). This makes a
  free/local computer-use-style loop technically attempted, not hypothetical.
- **[CUA (trycua)](https://github.com/trycua/cua)** — confirmed real (MIT-licensed, actively
  maintained): "open-source infrastructure for Computer-Use Agents... sandboxes, SDKs, and
  benchmarks... control full desktops," vision-language-model-based, not Claude-specific. Solves
  the "would need to build a harness from scratch" problem. **Not confirmed:** whether it
  supports a local Ollama backend for the decision-making model — its top-level docs/README
  contain no mention of Ollama, local models, or a pluggable provider abstraction; the actual
  `cua-agent` package's provider-selection code was not reached (wrong guessed path, then a
  context constraint stopped further digging). Open question, not resolved either way.
- **Unverified, do not build on without independent confirmation:** "Open Computer Use (Yambr)"
  could not be found via search at all despite a later, very detailed third-party description of
  its internals — that specificity does not make it verified. "Claw Code Agent" and "LiteLLM
  Agent Platform" were not checked either way. **litellm is confirmed NOT already integrated
  into `ai_lab`** (a single passing mention in one old session-close note, not real code/config/
  dependency anywhere) — "we have this already" does not hold; it would need adding fresh, same
  as any other new dependency, and swarm-lab's own established, working pattern is raw Ollama
  HTTP (`urllib` → `/api/generate`), no litellm anywhere in the codebase.
- Even with a working harness, the deeper open question is unchanged: whether any given free
  local vision model's GUI coordinate-grounding accuracy is good enough for reliable play — a
  known, specialized hard problem, not solved just by a model having "vision" in its capability
  list. Untested here; would need direct measurement before trusting it.

---

## Outstanding operational item — not yet resolved, flagging so it isn't lost

**`bcd-wake` (PID 69618) and `bcd-b-free` (PID 69073) are currently paused via `kill -STOP`**,
done this session to get a clean Ollama latency measurement, and **have not been resumed** —
plan-mode restrictions blocked the follow-up `kill -CONT` before this write. Resume with:
`kill -CONT 69618 69073` (verify PIDs are still current via `ps -p 69618,69073` first, since
launchd may have cycled them). Do this before treating either daemon's absence as intentional.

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

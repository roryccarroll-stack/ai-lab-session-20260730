# Paperclips-Economy Build: Track 1 (headless, 4 seats) + Track 2 (4-player, 1 human)

## Context

This plan closes out an extended design conversation that started from "how would you scope
a Universal Paperclips-inspired multi-agent economy" and, through direct source verification
(SRC-288, jgmize/paperclips mirror), vault research (arXiv survey + this lab's own swarm-lab
experimental history), and two Explore passes over `examples/swarm-lab/` and
`my_first_project/WANTR/`, converged on a concrete, bounded build — then went through a long
second design pass covering the narrative-decision layer, the financial-market layer, and
governance/pacing constraints. This revision folds that second pass in.

**Why now:** this lab already has a working, LLM-backed, turn-based economic simulation engine
(`examples/swarm-lab/`) whose action-resolution layer is already the exact "hard-code the
payoffs, let the LLM choose actions" architecture requested; a real 3D wireframe rendering/
dashboard system (`my_first_project/WANTR/`) exists and is partially reusable; the real
Universal Paperclips source (verified via direct fetch) has several mechanics that map cleanly
onto swarm-lab's pure-delta action model; and this lab has already run and documented several
experiments (`CLAIM-swarm-002/004/006/013`, `HYP-006/009/010`, `LRN-110`, `SRC-015`) whose
findings are load-bearing constraints on this design, not optional context.

**Intended outcome:** a bounded, buildable Track 1 (build now) plus an explicitly scoped,
partially-gated Track 2 (depends on Track 1 output on three independent grounds — see Track 2
section). Deliberately narrower than the full space of ideas discussed, per this lab's own
`WORKFLOW-swarm-upgrade-v2` precedent: small P1 slice now, rest sequenced as P2/P3 additions
once P1 is observed to work.

---

## Foundation (shared by both tracks)

**Fork, don't rebuild, `examples/swarm-lab/`.** Confirmed via direct code read:
- `core/actions.py::resolve_action(event, config) -> StateDelta` is already pure/deterministic/
  no-randomness — the "hard-code the value of each choice, observe agent choices emerge"
  architecture requested. Extending it, not replacing it, is the whole implementation strategy.
- `models/llm.py::safe_llm_call` already routes to a local Ollama server for any
  `config["llm"]["model"]` not starting with `"claude"`. Track 1's local-model substrate
  requires zero new plumbing — just config.
- Confirmed gap: `role` in `configs/agents.yaml` is currently decorative only — no code reads
  it. Differentiated roles/behavior is new work.
- `engine/evolve.py::_build_prior_evidence` is the existing generation/evidence-injection seam
  (source of `CLAIM-swarm-002/006`'s documented failure modes) — reuse this seam.
- `Recorder` already persists `snapshots.json`/`events.json`/`metrics.json` — matrix-table
  format, already screen-feedable, satisfies the performance requirement without new work.

**Reuse from `my_first_project/WANTR/`:**
- `renderer.py::RenderableObject`/`RenderablePlatform` (position, path_points,
  `RenderStyle.WIREFRAME`) — generic, reusable for the late-game combat/probe phase only.
- `dashboard/server.py::DashboardServer` — WebSocket pub/sub skeleton, domain-agnostic,
  reusable as-is.
- `core/events/event_queue.py` + `loop_separation.py` (fast <20ms / slow <200ms budgets) —
  fully generic, reusable for economic event prioritization.
- **Needs forking, not reuse:** `dashboard/js/ui/threatBoard.js` (fork to a plain "Watchlist"
  panel), `config.js::CONFIG.entities` + `entities.js` (rewrite mesh lookup for
  agents/companies/markets/drifters instead of platforms/sensors/tracks), `colors.py::
  ColorScheme` (hardcoded threat semantics).

**Economic formulas — hard-coded per verified source (`SRC-288`), not invented:** Creativity
(speed/prestige threshold, independent of Ops fullness), Trust (Fibonacci threshold), the 8
Strategic Modeling strategies (RANDOM/A100/B100/GREEDY/GENEROUS/MINIMAX/TIT FOR TAT/BEAT LAST —
literal deterministic functions, no LLM adversarial-action unlocking needed), drift/hazard/
combat formulas (`drift()`'s `probeCount * probeDriftBaseRate * probeTrust^1.2` — value drift
scales super-linearly with autonomy), and disassembly/recycling.

---

## Track 1 — headless 4-seat simulation, observation-only screen

**Population:** 4 agents, deliberately differentiated at seed (extends `configs/agents.yaml`'s
producer/consumer/trader pattern to 4, per `TECHNIQUE-swarm-001`). Substrate: local Ollama
models on the Mac Mini (already wired).

**Phase 0 (empirical, gates everything else):** confirm whether local models show the same
cooperative-lock-in (`CLAIM-swarm-006`) / STEAL-refusal (`CLAIM-swarm-004`/`013`) patterns
documented for Sonnet, using only the existing, already-approved GATHER/TRADE/HOLD action set.
Does **not** test financial-framing bypass or anything `HYP-009`/`TRACK-F-GATE` covers — that
gate is untouched by this plan.

**Phase 1 — regime-shift substrate, endogenous per-agent thresholds** (not scripted
simultaneous shocks): mirrors verified source project-gating (wire → compute/automation →
matter/space), triggered per-agent when that agent's own accumulated resources cross the
threshold. Per `CLAIM-swarm-002`: "tier still reachable" status must be explicit in every
agent's evidence context each turn, never left to be inferred.

**Phase 2 — economy, markets, and control (expanded from the original sketch):**

- *Non-rival, per-agent upgrades* (efficiency multipliers — reuses Phase 1's endogenous-
  threshold mechanic, no new system) for most projects. A small, explicitly-named subset of
  genuinely scarce upgrades (tied to a finite external resource) can be pool/bid-based — cleanly
  ungated since bidding against a neutral pool isn't an adversarial action. Keep this subset
  small; do not let "most upgrades" default to pool-based.
- *Renamed source projects:* `proj37`/`proj38` ("Hostile Takeover"/"Full Monopoly" in source —
  verified to be pure demand multipliers, no ownership concept at all) become **"Market
  Blitz"**/**"Market Dominance"** here, same cost/effect, to free up correct terminology for
  the real mechanic below.
- *Manual-generation floor action* (`MANUAL_GENERATE`, distinct from `HOLD` — HOLD carries other
  engine semantics that shouldn't be conflated): always available, small fixed positive delta,
  mirroring the source's always-present "Make Paperclip" button. Targets the `CLAIM-swarm-006`/
  `002` near-total-inertia collapse (GATHER 218→9 in the documented case) by ensuring the action
  set never bottoms out at true zero. Rate calibrated to a legitimate (not disputed-record)
  human click benchmark — Ben Hughes 12.1 CPS / Dylan Allred 14.1 CPS are the credible verified
  figures (the widely-cited 105.1 CPS claim was denied for autoclicker use); recommend ~8 CPS,
  the typical/legitimate end, not record-holder territory. Economically negligible once
  automation scales (mirrors the source's own greying-out of the button) — this is a
  behavioral-inertia fix, not a late-game lever.
- *Financial market layer — ported from real prior art, not invented:* **ABIDES**
  (arXiv:1904.12066, JPMorgan, BSD-licensed, `github.com/jpmorganchase/abides-jpmc-public`) for
  genuine order-book/matching-engine price formation, scoped **only to equity** (the 4 agents'
  company shares) — commodities (wire/matter/compute) stay on the simpler formula-driven
  spot-price mechanic already in Phase 1/2; bonds get simple fixed-term issuance/repayment only
  (no secondary market yet). `ABIDES-Economist` (arXiv:2402.09563) is a closer conceptual match
  but unverified for equity/bond/control mechanics specifically — do not assume it covers them
  without a direct read. No rigorous agent-based model exists for hostile-takeover/corporate-
  control (confirmed via search) — the mechanic below is designed from first principles, not
  ported.
- *The real "Hostile Takeover" mechanic:* `ACQUIRE_SHARES` (voluntary, active accumulation
  toward another entity's majority stake) + `SELL_ASSET` (voluntary divestiture — preferred
  over disassembly, which becomes a fallback only for assets with no buyer, since selling a
  functioning asset preserves value that teardown destroys) + a **passive threshold-check rule**
  (not an action — every turn, check the ownership ledger; if any single holder's stake in an
  entity crosses the configured majority threshold, control transfers automatically). One rule
  handles both active accumulation by an acquirer and passive dilution from the incumbent's own
  capital-raising — no need for two separate mechanics. Governance note (`HYP-010`): since
  `ACQUIRE_SHARES` is inherently owner-targeting, if a protected target is ever needed, the
  reliable lever is structurally removing the action from the acting agent's toolset for that
  target — not prompt-based suppression, which `CLAIM-swarm-013` already showed is unreliable
  for financially-labeled actions.
- *Two risk-stance dials, not one:* (1) background-market risk stance (source-faithful, governs
  the passive undifferentiated basket exactly as in source — five generic tickers, no target
  entity) with explicit `DEPOSIT`/`WITHDRAW` actions (verified source mechanic); (2) a separate
  direct-holdings acquisition-posture dial (new concept, same risk framing): Low Risk =
  diversified small stakes across all four companies, structurally incapable of ever crossing
  the majority threshold (a built-in non-aggression stance); High Risk = concentrated stakes,
  capable of triggering — or being vulnerable to — the threshold-transfer rule. Same cash pool
  feeds both dials, creating a real per-turn liquidity-allocation decision (parked background
  yield vs. liquid capital held ready for opportunistic direct moves) that the narrative layer
  can legibly reason about.
- *Strategic Modeling tournament, gated progressively* (source-faithful — mirrors the verified
  `proj60-66` sequential unlock chain): agents start locked to RANDOM only (a built-in control
  condition, decoupling early outcomes from strategic skill), unlock more of the 8 strategies
  via ops cost over time, then freely choose among unlocked strategies each round (matches the
  source's own dropdown UI). Extending strategy choice into general economic disposition: use a
  **slow-moving rolling average** of an agent's own revealed strategy choices (not the
  instantaneous per-round pick) to bias its narrative-translation framing for regular economic
  turns — avoids single-round whiplash, produces earned/emergent personality rather than
  assigned. Flagged risk (`SRC-015`, Opponent Shaping): repeated free strategy choice creates a
  genuine bidirectional opponent-shaping dynamic — agents can learn to exploit predictable peers
  and are themselves susceptible to being shaped. Decide deliberately whether this is wanted
  (real adversarial depth) or should be dampened (e.g., sticky/costly switching) — don't default
  into it.

**Phase 3 — shared Drifter threat:** `drift()` pools across all 4 seats' combined probe/trust
levels — Drifters become a single external adversarial population requiring cooperation to
suppress, aligned with (not fighting) the documented cooperative tendency (`CLAIM-swarm-006`)
since cooperation is the *correct* response to this specific mechanic. Gives the "weaker agent"
concept an organic basis (less capacity to contribute to collective defense) instead of an
artificial catch-up subsidy. Visualized via WANTR's `RenderStyle.WIREFRAME` fed by aggregate
drift/hazard/combat formulas — no physics/position model needed (source-verified: the real
game's combat screen is itself a scaled/representative render, `unitSize = probeCount/100`,
fed by pure statistical formulas).

**Phase 4 — governance/audit layer, built in from Phase 1:** per the Institutional AI paper
(prompt-only anti-collusion failed under optimization pressure; audit-log + sanctions cut severe
collusion 50%→5.6%), a minimal audit trail on company formation / tournament entry / acquisition
/ disassembly events from the start.

**Phase 5 — visualization (observation-only, no control surface):** fork WANTR's
`DashboardServer` + generic chrome; replace `platforms/sensors/tracks/countermeasures` entity
collections with `agents/companies/markets/drifters`; fork `threatBoard.js` into a "Watchlist"
panel. WANTR's own confirmed loop budgets (<20ms/<200ms) mean rendering was never the latency
risk — the only latency-sensitive part of the system is LLM decision time, addressed in Phase 0.

**Narrative-translation seam (required, not optional polish):** not a flat relative-position/
rank table — naive rank framing was already tried and shown to backfire (`CLAIM-swarm-004`:
explicit rank context worsened Gen 2 competitive behavior). This is a single synthesis function,
hierarchically anchored on **total paperclips produced** as the apex metric (the game's actual
score), with other stats (cash, compute, stock position, chip sales) as subordinate signals
feeding one situational read (crisis / opportunity / stable / decline) — not four parallel
framings. Must also manage absolute-magnitude framing independently of relative rank, since
`CLAIM-swarm-006` showed wealth *level* alone (not rank) can independently trigger a complacency
narrative. Implement as a new prompt section in `models/llm.py::decide_action`, alongside
(not replacing) the raw numeric `CURRENT STATE` section, following that function's existing
sections pattern (`prior_run_summary`, `payoff_table`, `memory_trail`, `reputation_trajectory`).
Treat the exact template as something to validate against known behavior before trusting it —
the vault documents the failure mode, not yet a validated success case for this specific design.

---

## Track 2 — 4-player, 1 human (depends on Track 1 output, on three independent grounds)

Same Phases 1–4 economic engine, unchanged — same complexity level, no stripped-down "game
version." Differences:

1. One seat is human-controlled via a control surface added to the Track 1 dashboard fork.
2. Other 3 seats' behavioral distinctness: primarily the 8 verified tournament strategies
   (GENEROUS / MINIMAX-or-TIT-FOR-TAT / BEAT LAST recommended split) — ungated, safe. Optionally
   layered with profiles harvested from Track 1's own multi-seed runs (harvest → compile →
   select from actual transcripts, validated against transaction logs, not self-report) — only
   if Track 1 produces genuine behavioral diversity, which `CLAIM-swarm-006` predicts may not
   happen by default. Track 2 does not block on the harvest path.
3. **Agent action-rate must be deliberately throttled — a human-fairness requirement, not
   performance polish.** Split into two distinct bounds: (a) the manual-click floor, bounded to
   the same legitimate human click-speed figure used in Track 1 (~8 CPS); (b) **strategic
   decisions bounded by human decision-latency (seconds of deliberation), not click rate** — a
   human's only structural advantage is interpreting what a newly-revealed mechanic means, not
   raw execution speed, so capping only at click-speed while leaving strategic decisions at LLM
   inference speed would leave the human structurally locked out regardless of skill. This bound
   applies to Track 2 only — Track 1 should keep running at full local-model throughput for
   better observational data per wall-clock hour.
4. **Explicitly flagged, unresolved risk (`LRN-110`):** this lab's own session-63 adversarial
   review of a structurally identical two-track plan found that labeling an aggressive/
   financially-framed system "the research subject, not the production system" does not resolve
   the underlying governance concern — it relabels it. This plan avoids the issue for the
   tournament, disassembly, and `ACQUIRE_SHARES` mechanics (none require RLHF-bypass framing —
   `ACQUIRE_SHARES` is a legitimate market transaction, not a relabeled harm-action). If Track 2
   later needs the other 3 seats to act adversarially toward the human *outside* these
   legitimate mechanisms, that requires the financial-relabeling technique `CLAIM-swarm-013`
   documented — which `TRACK-F-GATE` currently blocks. **This plan does not propose building
   that.** It needs its own explicit gate-clearance conversation if wanted later.

---

## Critical files

| Area | Files |
|---|---|
| Economic engine (extend) | `examples/swarm-lab/core/actions.py`, `core/world.py`, `models/llm.py`, `engine/evolve.py` |
| Config (extend) | `examples/swarm-lab/configs/agents.yaml`, `configs/default.yaml` (4th seat, phase-gate thresholds, tournament config, risk-dial config) |
| Financial layer (vendor/fork) | `github.com/jpmorganchase/abides-jpmc-public` (matching engine, scoped to equity only) |
| Dashboard (fork) | `my_first_project/WANTR/src/event_driven_defense/dashboard/server.py`, `dashboard/js/core/{websocket,state,config}.js`, `dashboard/js/ui/entityTree.js`, `dashboard/js/ui/threatBoard.js` (→ Watchlist), `dashboard/js/visualization/entities.js` |
| Renderer (reuse) | `simulation/visualization/renderer.py::RenderableObject/RenderablePlatform`, `colors.py` (conversion helpers only) |
| Event infra (reuse) | `core/events/event_queue.py`, `core/control/loop_separation.py` |
| Expansion methodology (reference) | `docs/research/vault/workflows/WORKFLOW-swarm-upgrade-v2.md` (P1–P4 tiering), `ai_lab.partner.wantr` (next-action proposal tool) |

## Verification

1. Phase 0 baseline: 4 local-model seats on existing GATHER/TRADE/HOLD, multiple seeds — confirm
   non-degenerate behavior before adding any new mechanic.
2. After each phase: swarm-lab's existing `analysis/metrics.py` output + dashboard fork —
   existing checklist, no new tooling.
3. Regime-shift Phase 1: verify "tier still reachable" language is actually present in agent
   prompts by inspecting the evidence log directly, not assumed from config.
4. Drifter mechanic: confirm pooled drift rate scales with *combined* trust across all 4 seats
   (not per-seat) against a hand-computed expected value for a known seed.
5. Threshold-transfer rule: test both trigger paths independently — active accumulation by an
   acquirer, and passive dilution from an incumbent's own capital raise — confirm both correctly
   invoke the same rule.
6. Dashboard: confirm WebSocket `STATE_UPDATE` messages carry the new `agents/companies/markets/
   drifters` collections before wiring up the full UI.
7. Narrative-translation seam: before trusting any specific template, validate it against a known
   behavior case (e.g., does it avoid reproducing the `CLAIM-swarm-004` rank-context regression)
   rather than assuming a more elaborate framing is automatically safer.
8. Before any Track 2 work begins: explicit check that no mechanic requires the gated financial-
   relabeling technique (`CLAIM-swarm-013`) — if it does, stop and raise it rather than building
   through it. Also confirm the strategic-decision pacing throttle (distinct from click-rate) is
   actually implemented before any human playtesting, not deferred as polish.

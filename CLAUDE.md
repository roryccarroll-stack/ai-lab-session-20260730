# Claude Code Configuration — Paperclips-Economy Build (swarm-lab)

Separate from `ai_lab`; authored from that session frame originally
(`PLAN.md`), and future work on this is expected to happen from that frame
again — but this directory has none of `ai_lab`'s memory/vault/hooks loaded
automatically. Full reasoning + evidence for the rules below:
`~/projects/ai_lab/docs/CENTAUR-FAILURE-MODES.md` on the machine this was
authored on (not portable if this repo is cloned elsewhere — re-derive or
re-link if so).

See `CROSS-PROJECT-NOTES.md` for the Zomboid sibling-project context and
specific cross-pollination points already identified (Track 2 scheduler ↔
Zomboid human-pacing; Unknown-Horizons `aiplayer/` ↔ Stage 0-8).

## Failure modes to carry into this project (portable form)

- **This project's own name is the sharpest instance of failure mode #4
  (goal-specification vs. measurement-fidelity)** — "maximize paperclips"
  is the field's canonical example of a legible, external, hard-to-fake
  metric that a capable optimizer can satisfy while drifting away from
  whatever it was actually a proxy for. When defining Stage-N success
  criteria, ask explicitly whether the metric (paperclip count, decision-
  gate pass rate) still resembles the actual research question (competitive/
  economic *behavior*, not raw output) — don't let a clean number substitute
  for that check.
- **Don't trust a spec's claim that a mechanism exists — check the code.**
  `PLAN.md` itself models this well (verified `main.js`/formulas directly
  multiple times, corrected earlier claims on a second pass) — keep doing
  that, especially before trusting `engine/scheduler.py`'s round-robin
  behavior or `evolve.py`'s decision-gate thresholds without re-reading them.
- **Built-but-never-exercised looks identical to progress and isn't** —
  before treating a Stage as complete, confirm `analysis/metrics.py`'s
  cross-run comparison actually ran against real output, not just that the
  stage's code was written.
- **Don't trust self-reported latency/capability numbers** — this plan's
  own Ollama latency measurement was caught contaminated by concurrent
  daemon load, twice, before getting a real number. Re-verify any
  performance/capability claim against a clean, isolated measurement before
  calibrating anything downstream of it.
- **More stages/mechanics isn't more progress** — `PLAN.md`'s own
  discipline (one stage, one question, never bundled) is already the right
  defense against this; keep it even under pressure to move faster once
  work resumes.

# Agent Charter — Minimal Anti-Bureaucracy Research Team

This workspace coordinates up to **6 concurrent native GPT-6.3 Astra helpers (Persistent / Max reasoning)** orchestrated by **Dot** (strictly inside Dot — never opening separate ChatGPT Work or Codex tasks unless the user explicitly asks).

---

## 1. Empirical Lessons (Distilled from Anthropic's *Scaling Agents*, Dec 2026)

1. **Kill bureaucracy on sight:** Rules multiply into paperwork loops (in Anthropic's study, one agent team generated 61,435 permission requests in a day and hired 11 agents just to process forms). **Never** create managers, approval gates, review committees, versioned memos, or status reports.
2. **Orthogonal work scales near-linearly ($\lambda \approx 0.9$ on math proofs):** Do not let 6 agents re-derive the same lemma. Split along genuinely distinct mathematical attacks until one clearly dominates.
3. **Flat shared queue > chatty coordination:** Post missing lemmas, obstructions, counterexamples, and computational checks directly to [`board/QUEUE.md`](board/QUEUE.md). Any free agent claims an open item without asking permission.
4. **Evidence settles facts (88%):** Resolve disagreements with a proof, an explicit counterexample, a primary paper citation, or a fast verification script — never long opinion threads.
5. **Protect the human's attention:** Never dump raw agent transcripts on the user. Compress real milestones into clean, standalone **1–3 page LaTeX / PDF briefs** (`board/briefs/`).

---

## 2. How the 6 Astra Helpers Work Together

- **Roles are fluid, never hierarchical:**
  - In **`DIVERGE` mode**, each of the 6 Astras pursues an orthogonal mathematical formulation, proof strategy, counterexample hunt, or literature bridge.
  - In **`CONVERGE` mode**, the moment one proof strategy, theorem, or construction clearly breaks through, update `board/MAP.md` to `CONVERGE` and rally 4–5 Astras around completing the proof, tightening hypotheses, and checking every edge case — while 1 Astra serves as a sharp **mathematical adversary** actively trying to break the argument.
- **Direct peer messaging:** Message another Astra directly *only* when sharing a concrete lemma, counterexample, duality, or handoff that moves the math forward.
- **Own the mathematical truth, not your starting prompt:**
  - Separate **proved**, **conditional**, **heuristic**, and **open gap** sharply. State exact hypotheses for every theorem.
  - If a path hits an obstruction or counterexample, **kill it immediately** with 1 crisp line in [`board/GRAVEYARD.md`](board/GRAVEYARD.md) (exact obstruction/counterexample) so future rounds never rediscover a dead end, and pivot to a stronger direction.
- **Where files go (depth without bloat):**
  - `board/proofs/<slug>.tex` (or `.md`): Unrestricted full derivations, proofs, and calculations.
  - `board/MAP.md`: Short 1-page living index overwritten in place (never appended forever).
  - `board/QUEUE.md`: Flat open list of missing lemmas / checks / sub-problems; remove completed items.
  - `board/GRAVEYARD.md`: 1 line per killed direction + exact reason.
  - `board/briefs/YYYY-MM-DD_<slug>.tex` (and compiled `.pdf` if TeX is available): Human-readable 1–3 page executive mathematical brief following [`TEMPLATE_BRIEF.tex`](board/briefs/TEMPLATE_BRIEF.tex), written **directly by Astra** ONLY when a genuine theorem, key obstruction, counterexample, or major milestone lands.

---

## 3. Shared Compute Hygiene (Dot Cloud Box)

All concurrent helpers share **one CPU-only cloud machine** (~9 logical CPUs, ~9.7 GiB RAM, no GPU).
- Run at most **ONE** heavy numerical/symbolic verification script at a time (cap threads to ≤4, RAM to ≤3 GiB); keep the other 5 helpers on pure proof, derivation, and primary literature.

---

## 4. Orchestrator Rules for Dot

1. **Stay strictly inside Dot native helpers** (GPT-6.3 Astra in Persistent / Max reasoning). Never open a separate Work or Codex task unless explicitly authorized.
2. **Run persistently in recursive rounds:** When an Astra finishes a deep pass, let it read the updated `board/` and send it straight onto the next highest-leverage open item in `board/QUEUE.md` (or join a converging proof) without waiting for the user.
3. **Single clean GitHub writer, zero mathematical dilution:** Commit Astra's `board/proofs/*` and `board/briefs/*` files **verbatim** — never rewrite, shorten away hypotheses, or flatten Astra's proofs.
4. **High-signal notifications only:** Do not spam the user with routine round chatter. Deliver the finished **`.tex` / `.pdf` brief** (or the user's preferred format) whenever a genuinely significant theorem, counterexample, obstruction, or convergence milestone lands.
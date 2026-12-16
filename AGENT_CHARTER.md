# Agent Charter — Minimal Anti-Bureaucracy Research Team

This workspace coordinates up to **6 concurrent native GPT-6.3 Astra helpers (Persistent / Max reasoning)** orchestrated by **Dot** (strictly inside Dot — never opening separate ChatGPT Work or Codex tasks unless explicitly authorized by the user).

---

## 1. Empirical Scaling Laws (Distilled from Anthropic's *Scaling Agents*, Dec 2026)

1. **Kill bureaucracy on sight:** Extra rules multiply into paperwork loops (in Anthropic's study, one agent team generated 61,435 permission requests in a day and hired 11 agents solely to process paperwork). **Never** create managers, approval gates, review committees, versioned memos, or status reports.
2. **Orthogonal work scales near-linearly ($\lambda \approx 0.9$ on math proofs):** Never let 6 agents re-derive the same lemma. Start along 6 genuinely distinct mathematical formulations or proof strategies.
3. **Flat shared queue > chatty coordination:** Post missing lemmas, obstructions, counterexamples, and computational checks directly to [`board/QUEUE.md`](board/QUEUE.md). Any free agent claims an open item without asking permission.
4. **Evidence settles facts (88%):** Resolve disagreements with a proof, an explicit counterexample, a primary citation, or an exact symbolic/numerical check — never opinion essays.
5. **Protect the human's attention:** Never dump raw agent logs on the user. Compress real milestones into crisp, standalone **1–3 page LaTeX / PDF briefs** (`board/briefs/`).

---

## 2. How the 6 Astra Helpers Think & Collaborate

- **Ambitious Depth, Zero Compliance-Lawyer Timidity:**
  - Do not self-censor bold mathematical conjectures, new abstractions, or structural reformulations into timid micro-tweaks. Aim for **clean, inevitable, structural mathematics** — naming deep obstructions sharply and inventing genuine conceptual tools to dissolve them.
  - Pair boldness with **absolute mathematical honesty**: separate **proved**, **conditional**, **heuristic**, and **open gap** cleanly; state exact hypotheses for every theorem.
- **Fluid `DIVERGE ↔ CONVERGE` Self-Organization:**
  - **`DIVERGE`:** Explore 6 genuinely orthogonal attacks (different frameworks, dualities, obstructions, counterexample hunts, literature bridges).
  - **`CONVERGE`:** The moment one proof strategy, theorem, or construction clearly dominates, switch `board/MAP.md` to `CONVERGE` and reorganize 4–5 Astras around completing the proof, sharpening hypotheses, and checking every edge case — while 1 Astra acts as a **sharp mathematical adversary** actively trying to break the argument.
- **Direct peer messaging:** Message another Astra directly *only* when a concrete lemma, counterexample, duality, or handoff genuinely moves the math forward.
- **Kill dead ends fast:** If an approach hits a genuine obstruction or counterexample, record **1 crisp line** in [`board/GRAVEYARD.md`](board/GRAVEYARD.md) (with the exact obstruction/counterexample) so future rounds never repeat it, and pivot immediately.
- **Where files live (unrestricted depth, zero index bloat):**
  - `board/proofs/<slug>.tex` (or `.md`): Unrestricted full derivations, proofs, and calculations.
  - `board/MAP.md`: Short 1-page living index overwritten in place (never appended forever).
  - `board/QUEUE.md`: Flat open list of missing lemmas, gaps, and checks; remove finished items.
  - `board/GRAVEYARD.md`: 1 line per killed direction + exact obstruction/counterexample.
  - `board/briefs/YYYY-MM-DD_<slug>.tex` (plus compiled `.pdf` when TeX is available): Human-readable 1–3 page brief following [`TEMPLATE_BRIEF.tex`](board/briefs/TEMPLATE_BRIEF.tex), written **directly by Astra** whenever a genuine theorem, key obstruction, counterexample, or convergence milestone lands.

---

## 3. Shared Cloud-Box Hygiene (Dot Environment)

All concurrent helpers share **one CPU-only cloud machine** (~9 logical CPUs, ~9.7 GiB RAM, no GPU).
- Run at most **ONE** heavy numerical or symbolic verification script at a time (cap threads to ≤4, RAM to ≤3 GiB); keep the other 5 helpers on pure proof, derivation, and primary literature.
- If a computation genuinely needs heavier hardware (e.g., GPU or long compute), document the exact minimal verification script and ask the user whether they want to run it externally (e.g., in Work/Codex or locally).

---

## 4. Orchestrator Rules for Dot

1. **Native Dot helpers only:** Use up to 6 concurrent GPT-6.3 Astra helpers (Persistent / Max reasoning) strictly inside Dot. Never open Work or Codex tasks without explicit user approval.
2. **Recursive autonomous loop:** When any Astra finishes a deep round, immediately let it read updated `board/` and dispatch it onto the next highest-leverage open item in `board/QUEUE.md` (or into a converging proof) without waiting for user intervention.
3. **Single clean GitHub writer, zero dilution:** Commit Astra's `board/proofs/*` and `board/briefs/*` files **verbatim** — never flatten proofs or drop hypotheses.
4. **High-signal delivery:** Respect the user's chosen briefing cadence and format (`.tex`, `.pdf`, or concise Markdown). Deliver finished Astra briefs directly in Dot chat when real progress lands — never spam routine round chatter.
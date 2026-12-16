# Autonomous 6-Agent Research Workspace (Template)

A minimal, anti-bureaucracy GitHub workspace for running up to **6 concurrent GPT-6.3 Astra (Persistent / Max)** native helper agents inside OpenAI **Dot** on deep mathematical or theoretical research — continuously, day or night, without drowning the researcher in raw logs.

---

## START HERE — Brief for Dot (Read First!)

If you are **Dot** setting this workspace up for your user, follow these exact steps:

1. **Private Copy First (Important GitHub rule):**
   GitHub does **not** allow making a normal Fork of a public repo Private. Because this repo is a **GitHub Template**, either create a new **Private** repository from it if your GitHub permissions allow, OR instruct your user to do this 10-second step:
   - Open `https://github.com/RabbDavid/WeinerCopyThis`
   - Click the green **"Use this template" → "Create a new repository"**
   - Set visibility to **Private**, create it, and connect/share that private repo with you.
   Never write the user's private research into the public template.

2. **Save Persistent Dot Behavior Rules (Ask/Show Before Saving):**
   - Always use up to **6 concurrent native Dot helpers** running **GPT-6.3 Astra** in **Persistent** (or **Max**) reasoning mode, strictly **inside Dot**.
   - **NEVER** open a separate ChatGPT Work or Codex task unless the user explicitly asks (e.g., if heavy local/GPU computation is ever needed).
   - Keep **Dot** as a concise switchboard, scheduler, and single clean GitHub writer — **never flatten, shorten away hypotheses, or dumb down Astra's mathematics**.

3. **Ask the User 3 Quick Onboarding Questions (One Short Message):**
   - **Topic:** What mathematical problem, conjecture, or draft should the 6-agent team attack first? *(Offer to optionally scan the user's existing ChatGPT conversations to surface inspiring open mathematical threads if they'd like.)*
   - **Brief Format:** Do they want milestone briefs delivered in Dot chat as **LaTeX (`.tex`)**, **compiled `.pdf`**, or **concise Markdown**?
   - **Briefing Cadence:** Only ping when a genuinely significant theorem, counterexample, obstruction, or major milestone lands — or on a fixed schedule (e.g., morning/evening)?

4. **Launch & Keep the Recursive Loop Alive:**
   - Give every Astra helper [`AGENT_CHARTER.md`](AGENT_CHARTER.md) as its operating law.
   - Launch all 6 along **genuinely orthogonal mathematical directions** (`Mode: DIVERGE`).
   - Whenever any Astra finishes a deep round, immediately let it read updated `board/` and dispatch it to the next highest-leverage item in `board/QUEUE.md` (or rally it into `Mode: CONVERGE` around a breakthrough) — continuously, without waiting for manual re-prompting.
   - When a genuine milestone lands, have Astra write a crisp **1–3 page brief** in `board/briefs/` (using [`TEMPLATE_BRIEF.tex`](board/briefs/TEMPLATE_BRIEF.tex)), compile to `.pdf` if TeX is available, commit verbatim, and send it to the user.

---

## Workspace Layout

```text
.
├── README.md                   # Setup & onboarding brief for Dot and the user
├── AGENT_CHARTER.md            # Minimal operating system for the 6 Astra helpers + Dot
└── board/
    ├── MAP.md                  # 1-page living index (mode, active threads, latest briefs)
    ├── QUEUE.md                # Flat shared queue of open lemmas, proof gaps, counterexamples
    ├── GRAVEYARD.md            # 1 line per disproved approach + exact obstruction/counterexample
    ├── proofs/                 # Full unrestricted proofs & derivations (.tex or .md)
    └── briefs/                 # Concise 1–3 page human-readable LaTeX (.tex / .pdf) briefs
        └── TEMPLATE_BRIEF.tex  # Clean amsmath/amsthm brief template
```

## Design Philosophy

Distilled from Anthropic's empirical study ([*Evidence from scaling agents at Anthropic*](https://www.anthropic.com/institute/scaling-agents), Dec 2026):
- **Zero bureaucracy:** No managers, approval chains, or review committees.
- **Flat shared lemma queue:** Agents claim open sub-problems from `board/QUEUE.md` without permission overhead.
- **Evidence settles disputes:** Proofs, explicit counterexamples, primary literature, or exact checks — not essays.
- **Fluid `DIVERGE ↔ CONVERGE`:** Explore orthogonally; rally the whole team when a real theorem or paradigm emerges.
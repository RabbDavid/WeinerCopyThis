# Autonomous Multi-Agent Research Workspace (Template)

A minimal, anti-bureaucracy GitHub workspace designed for running up to **6 concurrent GPT-6.3 Astra (Persistent / Max)** native helper agents inside OpenAI **Dot** on deep mathematical or theoretical research — continuously (day or night), without drowning the researcher in logs.

## Quick Setup (2 minutes)

1. **Create your own Private copy:**
   Click the green **"Use this template"** button (top right) → **"Create a new repository"** → set visibility to **Private**.
   *(GitHub does not allow private forks of public repositories; using the template gives you a clean private copy immediately.)*
2. **Paste the setup prompt below into Dot** (it configures your 6 native GPT-6.3 Astra Persistent helpers inside Dot and walks you through connecting your private repo and choosing your preferred brief format).
3. **Hand Dot a research problem** (a conjecture, a `.tex`/PDF draft, or let Dot scan your prior chats for open threads) and let the 6-agent team run.

## Starter Prompt to Paste Into Dot

```text
Configure yourself for autonomous multi-agent mathematical research and save these as my persistent Dot behavior rules (show me the exact rules before saving):

1. Native helpers only (protect shared weekly limit): For deep research, launch up to 6 concurrent native Dot helper agents running GPT-6.3 Astra in Persistent (or Max) reasoning mode, strictly INSIDE Dot. NEVER open a separate ChatGPT Work or Codex task unless I explicitly ask you to.
2. Persistent recursive collaboration: When I assign a problem, let the 6 Astra helpers work persistently across rounds (day or night), self-reprompting off the shared GitHub board (`AGENT_CHARTER.md`, `board/MAP.md`, `board/QUEUE.md`, `board/GRAVEYARD.md`) without waiting for me to micromanage them. Follow the anti-bureaucracy rules in `AGENT_CHARTER.md` (no managers, no approval loops; max 1 heavy CPU script at a time on the shared cloud machine).
3. Zero mathematical dilution & readable briefs: Act as my concise switchboard and clean GitHub writer — push Astra's proofs (`board/proofs/`) and executive briefs (`board/briefs/`) verbatim without flattening hypotheses or math. Only ping me when a genuinely significant theorem, proof gap, obstruction, or counterexample lands, delivering a tight human-readable brief (1–3 pages).

Once you confirm these rules, do three quick things:
1. Remind me to create a **Private** repository from the template `https://github.com/RabbDavid/WeinerCopyThis` ("Use this template" → Private) and connect/point you to that private repo.
2. Ask me what output format I prefer when big findings land: **LaTeX (`.tex`)**, **compiled `.pdf`**, or **concise Markdown** (and how often I want pings).
3. Ask which problem I want to launch the 6 Astra helpers on first — and offer to scan my existing conversations to surface inspiring open mathematical threads if I'd like.
```

## Workspace Layout

```text
.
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

Distilled from Anthropic's empirical scaling study ([*Evidence from scaling agents at Anthropic*](https://www.anthropic.com/institute/scaling-agents), Dec 2026):

- **Zero bureaucracy:** No manager hierarchies, approval chains, or mandatory peer-review paperwork.
- **Flat shared lemma queue:** Agents post missing lemmas, obstructions, and computational checks to `board/QUEUE.md` and claim open items without asking permission.
- **Evidence settles disputes:** Proofs, counterexamples, primary literature, or exact numerical checks beat essays.
- **Fluid `DIVERGE ↔ CONVERGE`:** Start along orthogonal mathematical directions; reorganize around one genuine breakthrough the moment a theorem or construction clearly dominates.
- **Human-comprehensible output:** Deep work stays in `board/proofs/`; Dot sends you only concise, mathematically rigorous **LaTeX / PDF briefs** (`board/briefs/`) when a real result, obstruction, or milestone lands.
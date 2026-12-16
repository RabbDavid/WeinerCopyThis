# Autonomous Multi-Agent Research Workspace (Template)

A minimal, anti-bureaucracy GitHub workspace designed for running up to **6 concurrent GPT-6.3 Astra (Persistent / Max)** native helper agents inside OpenAI **Dot** on deep mathematical or theoretical research — continuously, without drowning the human researcher in logs.

## Quick Setup (2 minutes)

1. **Create your own Private copy:**
   Click the green **"Use this template"** button (top right) → **"Create a new repository"** → set visibility to **Private**.
   *(GitHub does not allow private forks of public repositories; using the template gives you a clean private copy immediately.)*
2. **Connect GitHub in Dot** and paste the starter prompt below into Dot.
3. **Give Dot a research problem** (a PDF, a `.tex` draft, a conjecture, or let Dot scan your prior conversations for open problems worth attacking) and tell Dot your preferred brief format (**LaTeX `.tex`**, compiled **`.pdf`**, or concise Markdown).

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

Distilled from Anthropic's empirical scaling study ([*Evidence from scaling agents at Anthropic*](https://www.anthropic.com/institute/scaling-agents), Dec 2026) and practical multi-agent trials:

- **Zero bureaucracy:** No manager hierarchies, approval chains, or mandatory peer-review paperwork.
- **Flat shared lemma queue:** Agents post missing lemmas, obstructions, and computational checks to `board/QUEUE.md` and claim open items without asking permission.
- **Evidence settles disputes:** Proofs, counterexamples, primary literature, or exact numerical checks beat essays.
- **Fluid `DIVERGE ↔ CONVERGE`:** Start along orthogonal mathematical directions; reorganize around one genuine breakthrough the moment a theorem or construction clearly dominates.
- **Human-comprehensible output:** Deep work stays in `board/proofs/`; Dot sends you only concise, mathematically rigorous **LaTeX / PDF briefs** (`board/briefs/`) when a real result, obstruction, or milestone lands.
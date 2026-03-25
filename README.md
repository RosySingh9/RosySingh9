# Hi, I'm Rosy Singh 👋

**I build AI products to understand them deeply enough to lead them.**

I'm an AI Product Manager at the intersection of LLMs, product strategy, and user research.
My approach: ship a real thing, learn from it, write about what I find.

---

## 🔨 What I'm Building

### [Themesis](https://github.com/rosysingh9/themesis)
> *Turn customer interviews into evidence-backed product decisions — scored, grounded, and dev-ready.*

A 5-agent AI pipeline that solves a real PM problem: too many interviews, not enough signal.

| Agent | What it does |
|---|---|
| **Ingestion** | Extracts pain points, quotes & feature requests from raw transcripts |
| **Synthesis** | Clusters themes across interviews using semantic topic modeling |
| **Recommendation** | Answers *"what should we build?"* with evidence-backed reasoning |
| **Eval / Judge** | Scores every recommendation on Helpful · Honest · Harmless before it reaches a PM |
| **Dev Tasks** | Expands approved features into sprint-ready stories with acceptance criteria |

**Stack:** n8n · Supabase (pgvector) · Claude Sonnet · Gemini 2.0 · Vercel

**Key design decision:** The Judge agent runs on a different model family than the generator — Claude judges Gemini outputs, not its own. Cross-family eval to eliminate self-grading bias.

---

## 🧠 What I'm Exploring Next

- Voice-to-insight: turning recorded discovery calls directly into structured themes
- Confidence calibration: when should an AI recommendation *not* be shown to a PM?
- Evaluating AI agents as a PM discipline — not just a model benchmark exercise

---

## 📚 Recent Learning

- ✅ **AI Evaluations: Foundations and Practical Examples** — LinkedIn Learning (2026)
- 📖 Currently exploring: LLM calibration, RAG architecture patterns, agent reliability

---

## 🤝 Let's Connect

I'm actively looking for **full-time AI PM roles** where I can build at the frontier of AI + product.

- 💼 [LinkedIn](https://linkedin.com/in/rosy1)

> *"The best way to understand what AI can do for a product team is to build the product yourself."*

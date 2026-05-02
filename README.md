# Maxi Veloso — Research & Analytical Portfolio

I work in operations and analysis, mostly on AI governance lately. What's here is three pieces of analytical work I've put out: a metric for AI compute market concentration, a fairness implementation toolkit, and an economic impact model. None is peer-reviewed — they are working artifacts. Code that runs, methodology that's documented, claims bounded by their evidence, and limitations stated upfront.

I'm using this page in place of a Google Scholar profile because the form asked for either, and a Scholar profile would misrepresent what I've actually done.

---

## Pieces

### 1. AI Compute Market Concentration Index (HHI)
*Methodology demonstration · September 2025 · ~1,000 LOC*

A rolling 4-quarter Herfindahl-Hirschman Index for the frontier AI compute market, blending hardware capacity (TFLOPs) and inference throughput (tokens) into a composite share. Found persistent high concentration (HHI ~2,845–2,857) across Q3 2024 – Q2 2025. Includes ±60% sensitivity bands and an illustrative governance-trigger framework.

The headline number is real; the inference-side data is opaque and the underlying assumptions are hand-tuned. I treat the metric as a flag for further investigation, not a settled measurement.

→ [Read the full piece](./hhi.md) · [Repo](https://github.com/maxiveloso/hhi-ai-market-concentration-index)

---

### 2. AI Fairness Audit & Automation Framework
*Implementation toolkit + 4 case studies · February 2026 · ~22,000 LOC*

A 74-technique fairness library (pre-processing, in-processing, post-processing, causal methods, validation) demonstrated through four progressive case studies — assessment, intervention, governance, and a config-driven automation pipeline (~2,700 LOC, MLflow-tracked). The intervention case study moves demographic parity from 0.27 → 0.90 on synthetic lending data with a 0.7% accuracy cost, validated with permutation tests at p < 0.001.

All four case studies use synthetic datasets with intentionally injected bias patterns, documented in the data metadata. The fairness algorithms are real implementations; the "business stakes" framing in some cases (e.g., "$2.3M contract retained") is illustrative, not a documented commercial outcome.

→ [Read the full piece](./ai_fairness.md) · [Repo](https://github.com/maxiveloso/ai-fairness-frameworks)

---

### 3. Economic Impact Proof-of-Concept for Educational Interventions (RightWalk Foundation)
*Applied methodology demonstration, non-AI domain · Nov 2025 – Feb 2026 · ~5,300 LOC*

A Lifetime NPV model for two interventions (Right-to-Education and apprenticeship placement) implemented by RightWalk Foundation in India. 77 sourced parameters in a Single-Source-of-Truth registry, 32 demographic-regional scenarios, Monte Carlo with 10,000 iterations, eight QA validation checks (all passing).

Included here because it demonstrates the methodological discipline I bring to applied research questions in domains where uncertainty is structural — parameter sourcing, layered sensitivity analysis, and honest scoping of what a proof-of-concept can and cannot say. The same habits transfer directly to AI safety and governance work.

→ [Read the full piece](./rwf.md) · [Repo](https://github.com/maxiveloso/rwf-economic-model)

---

## How to read this portfolio

Each piece follows the same structure: a TL;DR, a "what this is and isn't" framing, a methodology overview, an explicit limitations section, and deep-links to the specific files in the repo where you can verify the claims. I have tried to make the "honest limitations" section the most informative part of each piece — partly because that is what a careful reviewer would generate themselves, partly because it is what I would want to read first if I were on the other side.

If you only have time for one piece, I would suggest the AI Fairness one — it is the largest scope of work and the most directly relevant to the AI safety/governance space. If you want to evaluate methodological discipline in particular, the RWF model is the most rigorous of the three and the limitations section there is the most explicit.

---

## About me

Based in Montevideo, Uruguay. Operations and analysis background — Mercado Libre, then independent consulting since 2019. Credential in AI Ethics (Turing College, 2026). Currently a Fellow in the [CORDA Democracy Fellowship](https://www.cordademocracy.org), Project 6 (Integrity Disclosures for Generative AI in Democratic Information Environments), mentored by Joel Christoph at Harvard Kennedy School. MS Economics in progress at Universidad de la República. Bilingual (Spanish/English).

[GitHub](https://github.com/maxiveloso) · [LinkedIn](https://www.linkedin.com/in/maximilianoveloso/) · maxi@dissem.club

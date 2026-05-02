# AI Fairness Audit & Automation Framework

> A 74-technique fairness library and four progressive case studies (assessment → intervention → governance → automation), built on synthetic datasets with documented bias injection. The capstone is a YAML-driven, MLflow-tracked orchestration pipeline (~2,700 LOC) that runs measurement, transformation, and validated training under fairness constraints.

| | |
|---|---|
| **Type** | Implementation toolkit + 4 case-study demonstrations on synthetic data |
| **Date** | February 2026 (final capstone for the Turing College AI Ethics Consultant program) |
| **Scope** | Solo project · ~22,000 LOC · 74 techniques · 4 case studies · 1 production-style pipeline |
| **Repo** | [github.com/maxiveloso/ai-fairness-frameworks](https://github.com/maxiveloso/ai-fairness-frameworks) |

---

## TL;DR

I implemented a 74-technique algorithmic-fairness library spanning five families (pre-processing, in-processing, post-processing, causal methods, validation), with each technique a standalone module (~240 LOC average) including academic citation, parameter validation, and structured outputs. I then demonstrated the library through four progressive case studies — a lending audit, a lending intervention, a recruitment governance program, and a config-driven automation pipeline. The intervention case shifts demographic parity from 0.27 → 0.90 with a 0.7% accuracy cost (p < 0.001 on permutation tests, bootstrap CIs at 95%, 5-fold cross-validation). The capstone pipeline (Case 04, ~2,700 LOC) wraps all of this into a YAML-driven, MLflow-tracked orchestrator that runs measurement → preprocessing → training under fairness constraints → validation as a single command.

## What this is — and what it isn't

**This is** a methodology toolkit and a working orchestration pipeline. The 74 techniques are real implementations, not wrappers around AIF360 or Fairlearn — they include their own mathematical routines (e.g., geometric repair for Disparate Impact Remover, custom adversarial debiasing). The Case 04 pipeline is genuinely production-shaped: type-hinted, config-driven, and integrated with MLflow for experiment tracking.

**This is not** deployment evidence in real production systems at real companies. **All four case studies use synthetic datasets with intentionally injected bias patterns** — the bias being "detected" by the fairness techniques is, in each case, bias that was hard-coded into the data generator beforehand. The metrics reported (e.g., +231% demographic parity improvement) are real computational results on synthetic data, not measurements from real-world deployments. The "business stakes" framing in some cases (e.g., "$2.3M contract retained" in the EquiHire recruitment case) are *simulated scenarios* for governance demonstration, not historical commercial outcomes.

This distinction matters. The work demonstrates that the fairness techniques work as advertised on the bias scenarios they were designed for — which is the right standard for a methodology toolkit. It does not demonstrate that the techniques will detect unknown or proxy biases in messy production data, which is a separate (and harder) question.

## Methodology overview

**The library** is organized in five families totaling 74 techniques (~22,000 LOC):
- *Pre-processing* (11): transform data before training — Disparate Impact Remover, Reweighting, Learning Fair Representations, etc.
- *In-processing* (16): apply constraints during training — Adversarial Debiasing, Prejudice Remover, Exponentiated Gradient.
- *Post-processing* (7): calibrate outputs after training — Equalized Odds Threshold, Reject Option Classification, Calibration.
- *Causal* (17): counterfactual fairness, path-specific effects, mediation analysis.
- *Validation* (23): permutation tests, bootstrap CIs, sensitivity tests, fairness-utility tradeoff curves.

Each module is standalone with its academic citation in the docstring (e.g., Feldman 2015 for DIR; Zafar 2017 for Disparate Mistreatment).

**The case studies** progress through a maturity arc:
1. *Assessment* (Meridian Financial, lending) — bias diagnosis baseline framework.
2. *Intervention* (MidCity Bank, lending) — pre+in+post-processing applied; +231% demographic parity, –0.7% accuracy.
3. *Governance* (EquiHire, recruitment) — multi-team rollout with CEO-level reporting; +109% demographic parity, –1.9% accuracy.
4. *Automation* (FairML Pipeline, cross-domain) — the capstone toolkit.

**Statistical validation** is consistent across all cases: permutation tests (p < 0.001 typical), bootstrap confidence intervals at 95%, and 5-fold cross-validation on the synthetic datasets.

**Case 04 (the pipeline)**, in detail: a YAML config file specifies the input data, the protected attribute, the fairness metric to constrain, the techniques to apply, and the validation gates. A single `run_pipeline.py` orchestrates `measurement_module.py` → `pipeline_module.py` (preprocessing) → `training_module.py` (Fairlearn ExponentiatedGradient with DemographicParity constraint) → MLflow logging. The full pipeline is 2,727 LOC across the four modules. Configuration changes require no code changes.

## Honest limitations

These are the things a sharp algorithmic-fairness researcher would push back on. They are stated here so the work is evaluated for what it is — a strong methodology toolkit, not a deployment study.

1. **Synthetic data with intentionally injected bias patterns is a circular validation setup.** The recruitment dataset's metadata file ([`data/recruitment/recruitment_metadata.json`](https://github.com/maxiveloso/ai-fairness-frameworks/blob/main/data/recruitment/recruitment_metadata.json)) explicitly hard-codes things like a 28-point interview-score penalty for one demographic group and an experience-disparity multiplier of 0.78. The fairness techniques then "detect" and "correct" these biases. **This proves the techniques can find the biases they were designed to find, on the data they were given.** It does not prove they will find unknown biases, proxy biases through unobserved confounders, or biases generated by the model architecture itself. A researcher should read the case-study results as "the math works" rather than "this would solve a real production problem".

2. **Business-impact numbers are scenario assumptions, not historical outcomes.** The most prominent example is "$2.3M at-risk contract retained" in the EquiHire case study. Reading the case study, it is presented as a real-feeling business narrative (a "30-day termination notice from a major enterprise client"). It is in fact a *simulated stakes scenario* for governance and organizational-change demonstration. EquiHire is not a real company; the contract is not a real contract. The fairness intervention's *technical* performance on the synthetic data is a real computational result; the business outcome framing is illustrative.

3. **The "2-Tier RAG System" described in `methodology/rag-system.md` is a pattern I used internally to assemble the case studies — not a feature of the public toolkit.** The public repo does not include the RAG infrastructure (no pgvector, no embeddings, no retrieval API). The methodology page describes how the case studies were curated; it does not describe code that ships. The main README's framing of "2-Tier RAG" as a pipeline component overstates what the public toolkit can do automatically.

4. **Intersectional analysis is limited.** The case studies measure fairness on race and gender as separate protected attributes, not on the compound subgroups (e.g., Black women over 50) where group-fairness tensions are often most visible and where the most consequential failures appear in production systems.

5. **The fairness-metric scope is narrow.** The case studies operationalize Demographic Parity Difference (DPD) and Equal Opportunity Difference (EOD). Calibration fairness (Kleinberg's incompatibility theorem with EOD), fairness under distribution shift, and the Friedler-Scheidegger-Venkatasubramanian impossibility framing are mentioned briefly in [`methodology/fairness-metrics.md`](https://github.com/maxiveloso/ai-fairness-frameworks/blob/main/methodology/fairness-metrics.md) but are not exercised in the case studies. A real production decision typically requires an explicit choice between mutually incompatible fairness criteria; the case studies sidestep this by picking one criterion per case.

6. **The synthetic-data generation methodology itself is not deeply documented.** The bias *injection* is documented in metadata; the underlying feature generation (how `years_experience`, `interview_score`, `skills_match` are sampled and correlated) is not. Synthetic data can bake in artifacts that the fairness techniques then exploit. This is not a fatal flaw — the case studies are explicit about being demonstrations — but it is a reproducibility gap.

## Reproducibility & deep-links

If you want to read the work directly:

- [`case-studies/02-intervention-lending/README.md`](https://github.com/maxiveloso/ai-fairness-frameworks/blob/main/case-studies/02-intervention-lending/README.md) — the MidCity Bank case (+231% demographic parity, –0.7% accuracy). This case study's README is *explicit* about "real execution on synthetic data with statistical validation" — the model for how all four cases should be framed.
- [`case-studies/04-automation-pipeline/`](https://github.com/maxiveloso/ai-fairness-frameworks/tree/main/case-studies/04-automation-pipeline) — the 2,727-LOC YAML-driven MLflow pipeline (Case 04). The most defensible part of the work as a software artifact: production-shaped, config-driven, MLflow-integrated.
- [`data/recruitment/recruitment_metadata.json`](https://github.com/maxiveloso/ai-fairness-frameworks/blob/main/data/recruitment/recruitment_metadata.json) — explicit documentation of the bias injection used in the EquiHire case (race gaps, gender gaps, direct discrimination thresholds). This is the proof of methodological transparency: I am not hiding that the data is constructed.
- [`methodology/fairness-metrics.md`](https://github.com/maxiveloso/ai-fairness-frameworks/blob/main/methodology/fairness-metrics.md) — the discussion of metric tradeoffs and the impossibility theorem. Honest about the ground that the case studies do not cover.
- [`techniques/`](https://github.com/maxiveloso/ai-fairness-frameworks/tree/main/techniques) — the 74-technique library, organized by intervention family.

## Gaps & next steps

Three things I would build into a v2:

- An *adversarial validation track*: generate a synthetic dataset where the bias is injected *through unobserved proxies* (rather than directly into observed features), and then test whether the techniques still detect it. This would meaningfully strengthen the "does this work in messy data?" claim.
- An *intersectional case study*: extend at least one case to compound subgroups and surface where the group-fairness criteria become mutually incompatible. The interesting decisions in production are usually on the boundary between criteria, not inside any one of them.
- A clean separation between the *toolkit* (the 74 techniques + the pipeline) and the *case studies* (educational demonstrations). The current README presents them as one integrated thing, which conflates "the math is implemented correctly" with "this would work in your production system." Those are different claims and a research evaluator should be able to assess them separately.

The work is included here as substantive public AI-governance-adjacent output. It demonstrates the implementation discipline I bring to fairness methodology; it does not claim deployment evidence I do not have.

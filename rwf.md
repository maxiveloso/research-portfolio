# Economic Impact Proof-of-Concept for Educational Interventions in India (RWF)

> A Lifetime Net Present Value model for two interventions implemented by RightWalk Foundation in India: Right-to-Education enrollment support and apprenticeship placement. 77 sourced parameters, 32 demographic-regional scenarios, Monte Carlo with 10,000 iterations, eight QA validation checks (all passing). Included here as a methodology demonstration in a non-AI domain.

| | |
|---|---|
| **Type** | Applied economic methodology demonstration (non-AI domain) |
| **Date** | November 2025 – February 2026 |
| **Scope** | Volunteer engagement with [RightWalk Foundation](https://www.rightwalk.org) · ~5,300 LOC + 470-line technical appendix |
| **Repo** | [github.com/maxiveloso/rwf-economic-model](https://github.com/maxiveloso/rwf-economic-model) |

---

## TL;DR

I built a Proof-of-Concept Lifetime NPV model that estimates the present-value lifetime earnings benefit of two interventions implemented by RightWalk Foundation in India: Right-to-Education (RTE) enrollment support, and National Apprenticeship Training Scheme (NATS) placement. The model is parametrized with 77 inputs sourced from PLFS 2023-24 (wages by sector / education / region), academic literature (Mincer returns, treatment effects), and program data, all organized in a single-source-of-truth registry. It computes 32 demographic-regional scenarios (2 interventions × 4 regions × 2 genders × 2 locations), ranks them via tornado sensitivity and Monte Carlo (10K iterations), and validates the results against 8 internal QA checks (age-wage profile plausibility, NPV magnitude, regional heterogeneity logic, treatment-effect decay, decomposition closure — all passing). Headline output: average LNPV of ₹14.0L per RTE beneficiary and ₹34.4L per apprenticeship beneficiary, with the dominant value driver in both cases being formal-sector employment entry rate.

## Why this is in the portfolio

This piece is not AI safety or AI governance research. It is included because it demonstrates the methodological discipline I bring to applied research questions in domains where data quality, parameter sourcing, and uncertainty management are structural constraints — habits that transfer directly to AI-policy work, where similar tradeoffs (assumption transparency vs. analytical conclusions, reproducibility vs. novelty, deterministic precision vs. honest uncertainty bracketing) recur.

Specifically, the work demonstrates: (1) Single-Source-of-Truth parameter discipline (every numeric input has a citation, a confidence tier, and a sensitivity range); (2) layered uncertainty quantification (tornado one-at-a-time + Monte Carlo distributional + break-even analysis); (3) systematic internal validation (8 QA checks against benchmarks the model didn't see); (4) honest scoping (this is explicitly framed as a Proof-of-Concept, not a causal evaluation). These are the methodological habits I would carry into any research engagement.

## What this is — and what it isn't

**This is** a transparent applied-economics PoC: a model that brackets the lifetime earnings benefit of two interventions within plausible ranges, identifies the parameters that drive most of the variance, and exposes its assumptions so a reviewer can pressure-test them.

**This is not** a causal evaluation. There is no RWF beneficiary panel data; the treatment effects come from literature and program guidance, not from randomized assignment or quasi-experimental identification. The model can answer "if these parameters are correct, what is the present-value benefit?" — it cannot answer "what was RWF's causal contribution?". The repo includes a fully designed tracer-study proposal for that follow-up work.

## Methodology overview

**LNPV framework**:

```
NPV = Σ[t=0 to 40] (W_treatment(t) − W_control(t)) / (1 + δ)^t
```

with `T = 40 years` (working life, ages 22–62), `δ = 5%` (social discount rate; sensitivity tested at 3% and 8%), and `W(t)` computed via Mincerian wage equations with sector-specific real wage growth (formal: +1.5%/year; informal: −0.2%/year).

**Parameter Registry pattern** ([`src/parameter_registry_v3.py`](https://github.com/maxiveloso/rwf-economic-model/blob/main/src/parameter_registry_v3.py), 1,687 LOC). Every one of the 77 parameters is a structured object:

```python
@dataclass
class Parameter:
    value: float
    min_val: float
    max_val: float
    tier: int          # 1 = highest uncertainty, 3 = most reliable
    source: str
    unit: str
    description: str
```

The economic core ([`src/economic_core_v4.py`](https://github.com/maxiveloso/rwf-economic-model/blob/main/src/economic_core_v4.py), 2,106 LOC) imports the registry as the only source of numeric inputs — no hard-coded values in the calculation logic.

**Sensitivity stack** ([`src/sensitivity_analysis_v2.py`](https://github.com/maxiveloso/rwf-economic-model/blob/main/src/sensitivity_analysis_v2.py)):
- *Tornado* (one-at-a-time): rank parameters by NPV elasticity. For RTE the top driver is formal-sector entry probability (P_FORMAL_RTE); for apprenticeship it is placement rate (P_FORMAL_APPRENTICE).
- *Monte Carlo* (10,000 iterations): Tier-1 parameters sampled uniform across [min, max]; Tier-2 sampled triangular (mode = baseline); Tier-3 fixed. Outputs include mean, median, 5th/95th percentile, P(positive).
- *Break-even*: solve for the cost level at which BCR = 3 in each scenario.

**Validation** ([`src/m4_validation_qa.py`](https://github.com/maxiveloso/rwf-economic-model/blob/main/src/m4_validation_qa.py), 971 LOC). Eight benchmark checks the model was not trained on: age-wage profile shape (formal vs. informal), NPV sign and magnitude, break-even cost reasonableness, regional heterogeneity logic (South > North > East ranking), treatment-effect decay (apprenticeship premium half-life), sensitivity consistency, assumptions documentation, and decomposition closure (Mincer effect + Placement effect = Total NPV; max error 0.00%). All eight pass on the current parameter set.

## Honest limitations

These are the things a sharp impact economist would push back on. They are stated here so the work is evaluated for what it is — a transparent PoC, not a deployment-ready evaluation tool.

1. **This is a Proof-of-Concept, not a causal evaluation.** No RWF beneficiary longitudinal data was available; treatment effects are taken from literature (Muralidharan & Sundararaman 2013 for RTE test-score effects; RWF program data for apprenticeship placement rates). The model brackets *if-then* benefits; it does not measure *what RWF caused*.

2. **Selection-on-observables.** The model assumes treatment and control populations differ only in program participation. In reality, motivated families may self-select into private schools (RTE) or apprenticeships. Literature suggests selection bias can inflate observed treatment effects by 20–40%. The model's wide sensitivity ranges (e.g., P_FORMAL_RTE varied from 20% to 50% around the 30% baseline) provide some buffer, but do not formally adjust for this.

3. **The headline "RWF-only BCR 372× / 606×" is a leverage framing, not a causal ROI.** That metric divides the *total* lifetime benefits by RWF's *direct* contribution only (₹4–6K), excluding government subsidies, family contributions, and private co-finance from the denominator. It is mathematically correct as an "RWF leverage ratio" but is misleading if read as a causal return on RWF's investment alone. The more defensible cost-effectiveness metric is the **Full Societal BCR (14.3× for RTE, 23.0× for apprenticeship)**, which allocates total benefits over total costs across all funders. The README labels both clearly, but the larger number gets quoted more often.

4. **Apprenticeship wage-premium half-life of 12 years is an assumption, not a measurement.** No India-specific longitudinal apprenticeship-wage data exists; the global vocational-training literature suggests 10–20 years as a defensible range. The sensitivity analysis tests 5–30 years; results stay positive across the full range, but the central estimate is informed judgment, not observation.

5. **"100% positive scenarios" reflects model-baseline floors, not unconditional optimism.** The model's pessimistic-end parameter values (e.g., P_FORMAL_RTE floor of 20%) still leave treatment effects above the 9.1% control baseline. Genuinely negative-return scenarios would require fundamentally different program assumptions (e.g., zero or negative treatment effect on formal-sector entry). This is worth stating explicitly to anyone reading the headline as evidence of robust positive returns — the result is more "the model parameters cluster in a positive region" than "the program is robustly positive across all credible worlds."

6. **The cross-intervention comparison (RTE vs. apprenticeship) is structurally consistent but masks different causal mechanisms.** RTE is a multi-year education-pathway intervention whose labor-market effect lags by a decade or more; apprenticeship is direct labor-market placement with an immediate wage premium that decays. Both are reduced to "P(formal-sector entry) shift + wage premium" inside the LNPV framework. Numerically the comparison is well-defined; substantively, the two programs do quite different things.

7. **External validity is limited.** PLFS 2023-24 wages are population averages, not RWF-beneficiary-specific. Treatment effects from one Andhra Pradesh RCT may not generalize across all Indian states or to 2026 conditions.

The repo's `docs/TECHNICAL_APPENDIX.md` includes a Limitations section that covers most of these points; this document expands on that for a research-evaluator audience.

## Reproducibility & deep-links

If you want to read the work directly:

- [`src/economic_core_v4.py`](https://github.com/maxiveloso/rwf-economic-model/blob/main/src/economic_core_v4.py) — the LNPV calculation engine (2,106 LOC, type-hinted, docstring-covered). The Mincer wage model and intervention-specific counterfactuals live here.
- [`docs/TECHNICAL_APPENDIX.md`](https://github.com/maxiveloso/rwf-economic-model/blob/main/docs/TECHNICAL_APPENDIX.md) — the full 470-line technical reference. Every parameter is sourced; the limitations section is honest about selection bias and external validity.
- [`src/m4_validation_qa.py`](https://github.com/maxiveloso/rwf-economic-model/blob/main/src/m4_validation_qa.py) — the 8 QA validation checks. All passing on the current parameters.
- [`data/results/lnpv_baseline.csv`](https://github.com/maxiveloso/rwf-economic-model/blob/main/data/results/lnpv_baseline.csv) — the 32-scenario raw output. Direct audit input.
- Run it: `pip install -r requirements.txt && python scripts/run_baseline.py`. Outputs are deterministic (Monte Carlo seeded).

## Gaps & next steps

The repo already includes a fully scoped tracer-study proposal (sample size 1,200–1,600, 18-month design, ₹45–55L budget) that would convert this from a PoC into a causal evaluation. Beyond that:

- *Internal validity*: introduce a propensity-score-matched control group rather than relying on PLFS-aggregate counterfactuals.
- *Heterogeneity*: model treatment-effect heterogeneity rather than population averages — RWF beneficiaries are not the median Indian.
- *Non-pecuniary benefits*: the current LNPV is monetized only. Health, autonomy, and intergenerational effects are excluded; including them would tighten the cost-effectiveness story but also widen the uncertainty bands.

This piece is in the portfolio because it shows methodological discipline, not because it is AI research. The transferable habit is the same one any AI-governance research project requires: making your assumptions visible, testing what they cost you, and being clear about what your model can and cannot say.

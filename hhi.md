# AI Compute Market Concentration Index (HHI)

> A rolling 4-quarter Herfindahl-Hirschman Index for the frontier AI compute market, combining hardware capacity (TFLOPs) and inference throughput (tokens) into a composite share — with explicit uncertainty bands and an illustrative governance-trigger framework.

| | |
|---|---|
| **Type** | Methodology demonstration — operational metric for AI governance |
| **Date** | September 2025 |
| **Scope** | Solo project · ~1,000 LOC Python · governance proposal |
| **Repo** | [github.com/maxiveloso/hhi-ai-market-concentration-index](https://github.com/maxiveloso/hhi-ai-market-concentration-index) |

---

## TL;DR

I built a rolling 4-quarter HHI for the frontier AI compute market by blending hardware capacity (40% weight, in TFLOPs) with inference throughput (60% weight, in tokens processed) into a composite share per integrated entity (e.g., NVIDIA + OpenAI ecosystem; Google TPU + Gemini; Microsoft Azure + OpenAI partnership). Across Q3 2024 – Q2 2025 the HHI sits in the 2,845–2,857 range — well into "high concentration" territory by FTC merger-review conventions. The repo includes the calculator, the data inputs, ±60% sensitivity bands, an executive report, and a separate governance roadmap that proposes thresholds at which different policy responses might be warranted (audit access practices at HHI > 2,500; restrict anti-benchmark clauses at > 3,000; mandate interoperability at > 4,000).

## What this is — and what it isn't

**This is** a methodological case study in operational measurement of AI compute concentration: how do you build a single auditable metric when the underlying market data (especially inference-side) is largely proprietary? The repo shows one approach end-to-end — entity mapping, composite share construction, sensitivity bands, threshold-based triggers — and is structured so any input can be swapped in and the metric recomputed.

**This is not** a definitive market measurement. Inference-side data is opaque (no public API counts the tokens each provider processes), so the 60%-weighted inference dimension rests on triangulation from public statements, pricing, and rate limits. The metric should be read as **a flag for further investigation, not a settled empirical claim**. A different analyst with the same intent and different defensible inputs would produce a meaningfully different HHI.

## Methodology overview

The pipeline is implemented as a single Python module ([`src/ai_frontier_hhi_calculator.py`](https://github.com/maxiveloso/hhi-ai-market-concentration-index/blob/main/src/ai_frontier_hhi_calculator.py), 1,004 LOC):

1. **Ingest** — load hardware and inference market data from JSONs.
2. **Hardware shares** — compute provider TFLOPs capacity (NVIDIA H100, AMD MI300, Google TPU, Intel Gaudi) with availability factors, normalize to 0–1 shares.
3. **Inference shares** — estimate quarterly token throughput per provider (OpenAI, Anthropic, Google, Microsoft Azure, AWS, Meta) via triangulation (see Limitations §1 for details).
4. **Entity mapping** — group hardware + inference providers into 7 "integrated entities" reflecting strategic partnerships (e.g., NVIDIA_OpenAI_Ecosystem; Google_Integrated; Microsoft_Azure_OpenAI).
5. **Composite share** — blend `0.4 × hardware_share + 0.6 × inference_share` per entity.
6. **HHI** — `Σ(share²) × 10,000`, with a +200 vertical-integration bonus if any entity exceeds 30% in *both* dimensions (no entity triggers this in the current data).
7. **Sensitivity** — apply ±20%, ±40%, ±60% scenarios to compute uncertainty bands.
8. **Triggers** — evaluate the result against three illustrative thresholds and output the recommended governance action.

Outputs: a chart (PNG), an executive report (MD), data-product and trigger specs (JSON), and a complete results JSON with hashes and timestamps for downstream auditability.

## Honest limitations

These are the things a sharp AI-governance researcher would push back on, and which the repo's current README does not surface explicitly. They are presented here so the work can be evaluated for what it is — a transparent methodology demonstration, not a polished policy artifact.

1. **Inference estimates are load-bearing and hand-tuned.** The 60%-weighted inference dimension begins with a single anchor (Sam Altman's "100 billion words/day" from early 2024, converted to ~75B tokens/day) and applies hand-tuned quarterly growth multipliers (Q3 2024: 1.2×; Q4 2024: 1.5×; Q1 2025: 1.8×; Q2 2025: 2.1×) and provider-specific ratios (Anthropic: 15→38% of OpenAI; Google: 25→35%). These multipliers are *plausible* but not citation-backed — they reflect modeling judgment, not measured data. See [`src/ai_frontier_hhi_calculator.py#L259-L336`](https://github.com/maxiveloso/hhi-ai-market-concentration-index/blob/main/src/ai_frontier_hhi_calculator.py#L259-L336). Because inference is 60% of the composite and the most uncertain input, **the inference assumption set is the dominant driver of any HHI conclusion**.

2. **The 40/60 hardware/inference split is a modeling choice, not derived from first principles.** The intent is to weight inference (where Microsoft/Azure dominates) more than hardware (where NVIDIA dominates), reflecting the idea that "running models" matters more than "owning chips." This is interpretive. Sensitivity to the weighting itself (50/50? 30/70?) is *not tested* in the current pipeline.

3. **Entity mapping is illustrative, not validated against actual customer procurement.** The 7-entity grouping (e.g., "NVIDIA + OpenAI Ecosystem" as a single competitor) assumes tight strategic coupling that customers may not actually see. Cross-cloud purchasing is complex; OpenAI runs on Microsoft Azure, Anthropic on AWS and Google Cloud, etc. The mapping is a useful analytic frame for thinking about consolidation, but it is not derived from observed market behavior.

4. **The "frontier compute" market definition (>100B parameters) is conceptually defined in the README but not enforced in code.** The hardware and inference data inputs include all model sizes. A different boundary choice (>10B params? all model sizes?) would shift the shares.

5. **Governance triggers (2,500 / 3,000 / 4,000) are an illustrative proposal, not industry standard.** The 2,500 threshold is adapted from FTC merger-review guidelines (where it flags "highly concentrated" markets and triggers further investigation — *not* mandatory action). The 3,000 and 4,000 thresholds, and the specific actions tied to each level (anti-benchmark clauses; mandatory interoperability), are my own framework. They should be read as a thinking exercise about what graduated policy response *could* look like, not as recommended legislation.

6. **Data provenance is partial.** The calculator outputs are reproducible (file hashes are published in `evidence/`), but the upstream input data is sourced via opaque "WEB_SEARCH_N" references in the JSON metadata — without the URLs, dates, or methodology of the underlying searches. A reviewer cannot independently verify how the hardware-units and inference-token inputs were derived.

The repo's own [`evidence/evidence_package_summary.md`](https://github.com/maxiveloso/hhi-ai-market-concentration-index/blob/main/evidence/evidence_package_summary.md) acknowledges "Medium overall confidence" and explicitly flags inference-dimension reliability as the weakest link. The polished framing in the main README understates this; the limitations above are the more accurate read.

## Reproducibility & deep-links

If you want to read the work directly:

- [`src/ai_frontier_hhi_calculator.py#L259-L336`](https://github.com/maxiveloso/hhi-ai-market-concentration-index/blob/main/src/ai_frontier_hhi_calculator.py#L259-L336) — the token estimation methodology. The most consequential and most uncertain part of the pipeline.
- [`specs/ai_frontier_hhi_trigger_spec.json`](https://github.com/maxiveloso/hhi-ai-market-concentration-index/blob/main/specs/ai_frontier_hhi_trigger_spec.json) — the trigger thresholds and the actions tied to each. Read alongside the limitations note above.
- [`evidence/evidence_package_summary.md`](https://github.com/maxiveloso/hhi-ai-market-concentration-index/blob/main/evidence/evidence_package_summary.md) — the honest internal acknowledgment of "Medium confidence" in the inference dimension.
- [`governance/governance-roadmap.md`](https://github.com/maxiveloso/hhi-ai-market-concentration-index/blob/main/governance/governance-roadmap.md) — the broader governance framework proposed alongside the metric. Best read as a thinking exercise, not as recommended policy.
- Run it: `python src/ai_frontier_hhi_calculator.py` (after updating paths in `main()` per the README quickstart).

## Gaps & next steps

Several methodological pieces I would build into a v2:

- decompose sensitivity by *which provider's estimate is wrong*, not just by uniform ±60% on the final HHI;
- make the hardware/inference weighting a tested parameter (50/50, 30/70, 40/60) with a sensitivity surface;
- enforce the >100B parameter market boundary in code, and test the impact of moving it;
- replace the "WEB_SEARCH_N" source references with explicit URLs, snapshot dates, and a per-input confidence tier;
- separate the metric work from the governance proposal entirely. The HHI is a measurement; the trigger thresholds are a policy framework. Mixing them invites readers to grant the policy framework the authority that comes from the (apparent) precision of the measurement, when in fact the policy framework is just my proposal.

The work as it stands is a transparent first pass — a real piece of public analytical output on AI governance, not a settled measurement of compute concentration.

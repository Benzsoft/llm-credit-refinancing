# Evaluation protocol

## Reference sample

Manually verify 150 instrument-term records, including fixed, floating, floored, capped and PIK examples where present. Double-check at least 50 records and all unusual conventions. Document which contract types are absent from the pilot instead of manufacturing examples as empirical evidence.

Use training/development annotations for prompt design, a separate calibration set for thresholds and a final held-out test set for reporting. Split by the relevant entity/document group so near-duplicate passages or records do not appear on both sides. Keep human annotators blind to downstream outcomes where those outcomes could influence labels.

## Baselines

- Structured schedules only
- Regex extraction of rates and maturities
- Human-verified terms
- LLM extraction with structured-field reconciliation

## Primary evaluation measures

- Numeric extraction accuracy by units and rate basis
- Maturity-date exact match and amendment classification F1
- Coverage of fully specified contracts
- Observed-versus-implied coupon errors and sensitivity of exposure rankings

Report sample sizes and uncertainty, not only a headline score. Evaluate the entire pipeline: retrieval/candidate generation, parsing, labeling, linking and downstream economics. A high label score on already-perfect passages does not establish end-to-end performance.

## Proposed quality targets

These are engineering targets, not achieved results or publication guarantees. Freeze or revise them using development data only, then report final results honestly.

| Check | Initial target / decision rule |
| --- | --- |
| Schema validity | 100% of accepted annotations pass the schema; malformed outputs are logged as failures |
| Evidence location | 100% of accepted quotations can be located in preserved source passages |
| Evidence support | At least 95% support precision on an independently reviewed sample, with interval and sample size |
| Classification | Target macro-F1 of at least 0.80; always report every class and the abstention/coverage trade-off |
| Numeric/date extraction | Target at least 95% correct among evaluated fields under prespecified tolerances; report missingness separately |
| Economic result | No minimum sign, effect size, significance or predictive improvement; report null/negative results |
| Reproducibility | Frozen data/configuration reproduce deterministic outputs; saved LLM outputs reproduce the published analysis |

Targets must be adapted when a metric is not applicable (for example pair-resolution rather than numerical extraction). Do not present selectively applicable targets as all passed.

## Error analysis and robustness

- Audit hard negatives, negation, uncertain statements, changed units, repeated reporting and unsupported labels.
- Compare at least two model configurations and two prompt variants after freezing the labeling rubric; predefine which is primary.
- Run an LLM-removed ablation and compare incremental economic value against increased cost.
- Report abstentions, failed requests, unknown labels and missing sources in all denominators.
- Estimate uncertainty at the economic sampling unit; thousands of passages from ten firms are not thousands of independent firms.
- Propagate annotation/matching uncertainty into substantive conclusions with resampling, sensitivity bounds or a documented correction strategy.
- Check both feature availability and model-pretraining contamination. Model self-reported confidence is not a calibrated probability.

## Feasibility decision

Proceed with economic scenarios only for instruments with principal, rate basis, spread and relevant floor/cap/reset information sufficient for the selected formula. If fewer than 50 usable instruments remain, expand collection or narrow the paper to extraction and missingness rather than filling missing terms by assumption.

When a target fails, retain the evidence, narrow the claim and document the next collection or validation step. Never relabel synthetic results as empirical findings or suppress an unfavorable baseline.

# Research design

## Question, mechanism and unit

How do disclosed rate floors, maturity schedules and payment structures change measured exposure to refinancing pressure in private-credit portfolios?

Floating rates and contractual floors determine cash-interest pass-through; near-term maturities and amendments determine when borrowers face repricing or refinancing needs.

Unit: **BDC-borrower-instrument-report-date with a linked term-history table**.

Primary outcome: **Observed change in disclosed cash coupon following changes in the relevant benchmark rate, conditional on known reset conventions**.

Secondary outcomes: Disclosed maturity extensions, payment-in-kind amendments and mechanical changes in annualized interest expense under transparent rate scenarios.

## Testable hypotheses

- Explicit floors/caps and reset conventions explain coupon sensitivity beyond a simple floating-rate indicator.
- Near-term maturities are associated with different amendment patterns, conditional on observed instrument characteristics.

These are hypotheses, not findings. Register primary definitions and any confirmatory analysis before inspecting its final outcomes; label subsequent exploration separately.

## Estimation and design

- Create dated term histories, distinguishing reference-rate floor from all-in coupon floor and keeping fixed-rate loans separate. Record cash and PIK rates individually when available.
- For a simple uncapped floating-rate instrument with a benchmark floor use cash_rate = max(reference_rate, benchmark_floor) + cash_spread. Use a different formula for an all-in floor or cap; unknown conventions must not be silently assigned this formula.
- Simulate benchmark shifts of -200, -100, +100 and +200 basis points under stated assumptions. Annualized incremental interest is principal times change in cash rate under a constant-balance approximation; it is not a default forecast or a full cash-flow valuation.
- Study observed coupon and amendment changes with instrument/lender and period controls as the sample allows. Predetermine maturity buckets and compare alternative conventions and missing-data subsets.
- A benchmark change is not an exogenous monetary-policy shock. A causal extension must specify an external shock measure, timing, identifying assumptions and sufficient pre-period coverage before claiming monetary transmission effects.

## Comparison designs

- Structured schedules only
- Regex extraction of rates and maturities
- Human-verified terms
- LLM extraction with structured-field reconciliation

Retain simple baselines even if an LLM performs worse. Report sample alignment and computational budgets for fair comparison. Correct arithmetic in Python; do not ask an LLM to invent missing economic observations or calculate the final regression.

## Contribution and novelty audit

A validated contract-term panel and evidence on whether omitted textual terms materially alter economic exposure estimates. A generic rate slider is insufficient for a paper.

Before implementation, review at least 10 closely related papers and record their question, data, method, identification, result and limitations in a literature matrix. The sources in [SOURCES.md](SOURCES.md) are starting points, not an exhaustive review or certification of novelty. Identify the specific difference in economic question or validated measurement, not simply the use of a newer model.

## Validity threats

- Public footnotes may not disclose complete contracts, covenants or borrower financial statements.
- Benchmark mismatches and basis-point/percentage conversion errors can dominate estimated exposure.
- Short time coverage cannot support broad business-cycle claims.
- Mechanical interest scenarios do not identify distress probabilities or causal policy effects.

Separate model-measurement error from economic sampling uncertainty. Use a probability validation subsample or explicitly weighted validation design when estimating population error; rare-class enrichment alone is not representative. Propagate uncertainty through aggregation and analysis where practical and report human-only sensitivity results.

For historical forecasting, document the model's training cutoff and the public availability of every feature. A chronological train/test split is necessary but does not eliminate knowledge already present in model weights. A frozen-model prospective evaluation is the strongest practical fallback when training data are unknown.

## Paper outline

Working title: **Refinancing Pressure in Private Credit: Contractual Terms, Rate Exposure and Maturity Adjustment**

1. Introduction: economic problem, mechanism, contribution and scope.
2. Related work: closest economics and text-as-data papers, including differences from this design.
3. Data: sampling, source coverage, joins, timing, exclusions and access.
4. LLM measurement: taxonomy, prompts, model versions, human validation, cost and errors.
5. Empirical strategy: estimand, assumptions, baselines and uncertainty.
6. Results: primary outcome, comparison methods, economic magnitude and null findings when applicable.
7. Robustness: prompt/model sensitivity, missingness, alternative definitions and leakage checks.
8. Discussion: economic interpretation, limits, generalizability and next research steps.
9. Reproducibility appendix: code version, manifests, configurations, data dictionary and annotation rubric.

## Planned tables and figures

- Sample-flow and coverage table, including missing/abstained observations.
- Human-label agreement and LLM confusion/extraction-error table.
- Baseline-versus-LLM comparison with confidence intervals.
- Primary economic result and sensitivity figure.
- Cost/coverage and model/prompt robustness appendix.

No results exist yet. Choose the target journal or workshop only after evaluating the contribution; do not imply that a general software demo is already a scientific paper.

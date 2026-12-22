# Implementation roadmap

All milestones below are **planned**, not completed. Estimated pilot effort: 8-12 weeks for a contract-extraction and sensitivity pilot; causal extensions are a separate research stage.

| Stage | Work | Exit artifact |
| --- | --- | --- |
| 0. Literature and estimand | Review closest papers; fix question, primary outcome, population and novelty claim | Literature matrix and dated analysis plan |
| 1. Data feasibility | Audit 30 loan rows and footnotes and hand-calculate five rate scenarios before automating contract extraction. | Small source manifest, coverage table and manual reconciliation |
| 2. Vertical slice | Implement parsing, identities and one end-to-end non-LLM baseline | Reproducible pilot table with tested joins and units |
| 3. Annotation | Write rubric, build human reference labels and adjudicate disagreement | Versioned development/calibration/test labels |
| 4. LLM integration | Implement schema validation, evidence, cache, model/version logs and budgets | Extraction benchmark with costs and failures |
| 5. Economic analysis | Run prespecified baselines and primary analysis with uncertainty | Tables, figures, sensitivity and limitations |
| 6. Inspection and paper | Build read-only evidence app, write paper and audit reproduction | Research demo, manuscript and reproduction release |

## Blocking gate

Proceed with economic scenarios only for instruments with principal, rate basis, spread and relevant floor/cap/reset information sufficient for the selected formula. If fewer than 50 usable instruments remain, expand collection or narrow the paper to extraction and missingness rather than filling missing terms by assumption.

## Definition of done for the MVP

- Real permissible data have been collected and reconciled.
- LLM measurements have independent human evaluation and simple baselines.
- Python produces the primary outcome analysis and uncertainty from frozen inputs.
- Source-level inspection works for sampled results.
- A research report states what is and is not supported.

## Definition of done for a paper submission

- A documented literature comparison establishes a specific contribution.
- Data coverage and statistical precision support the claim.
- Robustness and leakage checks survive review.
- Code/data access and licensing are documented.
- The manuscript contains actual reproducible results; journal acceptance is never guaranteed.

## Costs and dependencies

Public data eliminate a mandatory commercial-data subscription, not all project costs. Human annotation, compute, storage and optional APIs require budgeting. Use a 20-example smoke run to estimate token usage before choosing a paid budget. No paid run or human recruitment is part of this repository setup. Optional local models require separate hardware/license evaluation; do not assume GPU access.

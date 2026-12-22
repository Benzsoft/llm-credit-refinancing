# Contract Terms and Private-Credit Refinancing Pressure

**Python research specification | Macro finance / monetary transmission / private credit | Project 6 of 7**

> Status: research design and implementation requirements only. The data pipeline, LLM integrations, dashboard and empirical analyses are **not implemented yet**. No findings, performance scores, trained models or publication claims are asserted.

## Research question

How do disclosed rate floors, maturity schedules and payment structures change measured exposure to refinancing pressure in private-credit portfolios?

**Economic mechanism:** Floating rates and contractual floors determine cash-interest pass-through; near-term maturities and amendments determine when borrowers face repricing or refinancing needs.

## Review and internship relevance

Keep but make contractual extraction central. The MVP measures interest-rate sensitivity and associations with refinancing pressure. A causal monetary-policy interpretation is a separate extension requiring external identification.

This project is designed to demonstrate large-dataset preparation, LLM-based text measurement, Python analysis and scientific writing. The current scope is primarily US public data; it does not claim global representativeness. A cross-country extension would require comparable data and a revised design.

## What the LLM contributes

Extract rate basis, spreads, floors, caps, cash versus payment-in-kind components, maturity dates and amendments from text and footnotes. Add semantic information that structured schedules alone do not consistently provide.

**Candidate paper contribution:** A validated contract-term panel and evidence on whether omitted textual terms materially alter economic exposure estimates. A generic rate slider is insufficient for a paper.

**Working paper title:** *Refinancing Pressure in Private Credit: Contractual Terms, Rate Exposure and Maturity Adjustment*

## Feasible starting scope

Pilot five BDCs over eight quarters; retain a clearly defined subset of debt instruments with comparable rate conventions and known principal. Extend only after full contract-term coverage is measured.

- **Unit of analysis:** BDC-borrower-instrument-report-date with a linked term-history table.
- **Primary outcome:** Observed change in disclosed cash coupon following changes in the relevant benchmark rate, conditional on known reset conventions.
- **Secondary outcomes:** Disclosed maturity extensions, payment-in-kind amendments and mechanical changes in annualized interest expense under transparent rate scenarios.
- **Estimated effort:** 8-12 weeks for a contract-extraction and sensitivity pilot; causal extensions are a separate research stage.
- **First implementation task:** Audit 30 loan rows and footnotes and hand-calculate five rate scenarios before automating contract extraction.

## Data

| Source | Access / limitations |
| --- | --- |
| [SEC BDC Data Sets](https://www.sec.gov/data-research/sec-markets-data/bdc-data-sets) | Schedules provide initial numerical fields; availability and units vary. |
| [BDC field documentation](https://www.sec.gov/files/bdc_readme.pdf) | Use the documented investment rate, spread, principal and maturity fields as extraction checks. |
| [SEC EDGAR report footnotes](https://www.sec.gov/search-filings) | Source for floors, caps, cash/PIK details and amendments. Full loan agreements may not be publicly available. |
| [New York Fed reference rates](https://www.newyorkfed.org/markets/reference-rates) | Official benchmark-rate reference. Match the actual disclosed convention; overnight SOFR is not a substitute for every term-SOFR or legacy benchmark. |

Public sources have been identified, but dataset coverage and a working end-to-end download have not yet been audited in this repository. No restricted administrative dataset or paid commercial database is assumed for the MVP. Human annotation and compute still have costs.

## Planned Python workflow

```mermaid
flowchart TD
    A["Source snapshots"] --> B["Clean and link records"]
    B --> C["LLM extraction with evidence"]
    C --> D["Human validation"]
    D --> E["Economic analysis"]
    E --> F["Tables, paper and inspection app"]
```

| Layer | Python tools | Purpose |
| --- | --- | --- |
| Acquisition and parsing | httpx, BeautifulSoup, lxml, pdfplumber | Cached source collection and document parsing |
| Data | pandas, PyArrow, DuckDB | Tables, joins, Parquet storage and local analytical queries |
| LLM integration | httpx, Pydantic; optional Transformers | Provider-neutral inference and structured outputs |
| Retrieval | scikit-learn; optional Sentence Transformers | Keyword/TF-IDF baseline and embedding comparison |
| Economics and evaluation | NumPy, SciPy, statsmodels, scikit-learn, linearmodels, rapidfuzz | Estimation, uncertainty and project-specific analysis |
| Reporting | matplotlib, Streamlit | Reproducible figures and evidence inspection |

Python 3.11 or 3.12 is the initial target. A laptop with roughly 16 GB RAM is a reasonable pilot starting point when inference is hosted and files are processed in chunks; this is a planning estimate, not a benchmark. Local large-model inference has model-specific memory/GPU requirements. No model training from scratch is required.

## Repository contents

| File | Purpose |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional requirements, acceptance criteria, scope and constraints |
| [docs/RESEARCH_DESIGN.md](docs/RESEARCH_DESIGN.md) | Hypotheses, estimands, methods, validity threats and paper outline |
| [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) | Planned schemas, units, identities and provenance |
| [docs/EVALUATION.md](docs/EVALUATION.md) | Gold-standard annotation, baselines and evaluation protocol |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Milestones and go/no-go criteria |
| [docs/SOURCES.md](docs/SOURCES.md) | Data, methods literature and Python documentation |
| [prompts/extract.md](prompts/extract.md) | Draft evidence-grounded task prompt |
| [schemas/annotation.schema.json](schemas/annotation.schema.json) | Common annotation interchange schema |
| [configs/pilot.json](configs/pilot.json) | Pilot settings; configuration specification, not an executable runner |
| [requirements.txt](requirements.txt) | Proposed base Python dependencies |
| [requirements-llm.txt](requirements-llm.txt) | Optional local-model and embedding dependencies |
| [.env.example](.env.example) | Empty credential/configuration placeholders |

## Preparing a development environment

```bash
git clone https://github.com/Benzsoft/llm-credit-refinancing.git
cd llm-credit-refinancing
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\Activate.ps1`. Optional local models/embeddings use `python -m pip install -r requirements-llm.txt`; they can require substantial downloads. Dependencies are proposed ranges, not a tested lockfile. The commands above prepare an environment only; no application or analysis command exists yet. Implementation should begin with [the roadmap](docs/ROADMAP.md).

## Evaluation and limits

- Numeric extraction accuracy by units and rate basis
- Maturity-date exact match and amendment classification F1
- Coverage of fully specified contracts
- Observed-versus-implied coupon errors and sensitivity of exposure rankings

**Feasibility gate:** Proceed with economic scenarios only for instruments with principal, rate basis, spread and relevant floor/cap/reset information sufficient for the selected formula. If fewer than 50 usable instruments remain, expand collection or narrow the paper to extraction and missingness rather than filling missing terms by assumption.

- Public footnotes may not disclose complete contracts, covenants or borrower financial statements.
- Benchmark mismatches and basis-point/percentage conversion errors can dominate estimated exposure.
- Short time coverage cannot support broad business-cycle claims.
- Mechanical interest scenarios do not identify distress probabilities or causal policy effects.

Publication potential is conditional on a demonstrable contribution and honest evaluation. Negative/null results are valid; never tune the sample to force the proposed hypothesis. Data and source documents retain their original terms. No license grant is added in this initial specification; choose a code license before a software release.

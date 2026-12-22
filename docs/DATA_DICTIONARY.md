# Data dictionary and provenance

This is a planned schema; field names may be refined after the pilot. Record all changes in a versioned migration note.

## Analysis unit

BDC-borrower-instrument-report-date with a linked term-history table.

## Project fields

| Field | Type | Definition / constraint |
| --- | --- | --- |
| instrument_id | string | Audited loan identity across reports |
| accepted_at | UTC datetime | Public availability of terms |
| principal | nullable decimal | Reported currency/scale normalized |
| rate_type | enum | fixed / floating / mixed / unknown |
| reference_basis | nullable string | Exact benchmark and tenor |
| cash_spread_bps | nullable decimal | Basis points added to the reference rate |
| floor_type | enum | benchmark / all_in / none_explicit / unknown |
| floor_rate | nullable decimal | Annual decimal fraction with original quoted unit |
| cap_rate | nullable decimal | Known cap with convention |
| pik_rate | nullable decimal | Noncash accrual component |
| maturity_date | nullable date | Current contractual maturity as disclosed |
| reset_convention | nullable string | Timing and benchmark reset details |

## Common source/annotation fields

| Field | Type | Meaning |
| --- | --- | --- |
| source_id | string | Stable source record identity, independent of local path |
| source_url | URI | Exact public source or authorized data endpoint |
| available_at | UTC datetime or explicit unknown | When the information became publicly available; not download time |
| downloaded_at | UTC datetime | Acquisition timestamp |
| source_version | string | Filing accession, database release or archive version |
| content_checksum | string | Integrity identifier for the stored snapshot |
| passage_id | string | Source and deterministic passage locator |
| start_offset / end_offset | integer | Offsets into the preserved source representation |
| label | enum | Task label or explicit abstention |
| evidence | list | Source ID, passage ID and exact supporting quotation |
| attributes | object | Project-specific extracted terms defined above; version and validate before production |
| model_id / model_revision | string | Actual model and immutable revision when available |
| prompt_version | string | Versioned prompt identifier |
| run_id | string | Execution configuration and manifest identifier |
| review_status | enum | unreviewed / accepted / corrected / rejected |

## Storage conventions

- Raw snapshots: local `data/raw/`, immutable and excluded from Git.
- Intermediate tables: local `data/interim/`, typed Parquet with schema version.
- Analysis tables: local `data/processed/`, frozen manifest and explicit primary key.
- Model-response cache: local `data/cache/`, configuration/model-version aware, excluded from Git.
- Outputs: local `outputs/`, reproducible tables, figures and run manifests; publish only reviewed artifacts.
- Human reference labels: separate development/test splits with an adjudication ledger; publish only when source terms permit.

## Join and missingness rules

Identifiers are strings, with no silent removal of leading zeros. Specify whether each join is one-to-one, one-to-many or many-to-one and report unmatched rows. Null means unknown/missing; false and zero are observed values. Absence of a disclosure is not automatically absence of the economic condition. Keep `abstain`, `not_applicable`, `parse_failure` and `source_unavailable` distinguishable in quality reports.

Dates use ISO 8601 and explicit time zones. Store original and normalized monetary/rate units together. Preserve original publication versions; a later amendment cannot retroactively supply a historical predictor. Never merge current labels into historical outcomes without a defensible availability date.

## Data sources

| Source | Access / limitations |
| --- | --- |
| [SEC BDC Data Sets](https://www.sec.gov/data-research/sec-markets-data/bdc-data-sets) | Schedules provide initial numerical fields; availability and units vary. |
| [BDC field documentation](https://www.sec.gov/files/bdc_readme.pdf) | Use the documented investment rate, spread, principal and maturity fields as extraction checks. |
| [SEC EDGAR report footnotes](https://www.sec.gov/search-filings) | Source for floors, caps, cash/PIK details and amendments. Full loan agreements may not be publicly available. |
| [New York Fed reference rates](https://www.newyorkfed.org/markets/reference-rates) | Official benchmark-rate reference. Match the actual disclosed convention; overnight SOFR is not a substitute for every term-SOFR or legacy benchmark. |

Public availability does not automatically grant unrestricted redistribution. Publish download manifests, allowed small examples and derived measurements as permitted by each source. Use synthetic fixtures only for functional tests and mark them explicitly as synthetic.

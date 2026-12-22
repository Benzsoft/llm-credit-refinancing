# Sources and reading list

Prepared 2026-12-22. These are primary-source entry points, not an exhaustive literature review. Verify current terms, schema versions and model documentation at implementation time. Public pages were identified during design; no complete corpus has been downloaded or validated here.

## Data and scope

| Source | Access / limitations |
| --- | --- |
| [SEC BDC Data Sets](https://www.sec.gov/data-research/sec-markets-data/bdc-data-sets) | Schedules provide initial numerical fields; availability and units vary. |
| [BDC field documentation](https://www.sec.gov/files/bdc_readme.pdf) | Use the documented investment rate, spread, principal and maturity fields as extraction checks. |
| [SEC EDGAR report footnotes](https://www.sec.gov/search-filings) | Source for floors, caps, cash/PIK details and amendments. Full loan agreements may not be publicly available. |
| [New York Fed reference rates](https://www.newyorkfed.org/markets/reference-rates) | Official benchmark-rate reference. Match the actual disclosed convention; overnight SOFR is not a substitute for every term-SOFR or legacy benchmark. |

## Related research to review before claiming novelty

| Work | How to use it |
| --- | --- |
| [Indirect Credit Supply: How Bank Lending to Private Credit Shapes Monetary Policy Transmission](https://www.federalreserve.gov/econres/feds/indirect-credit-supply-how-bank-lending-to-private-credit-shapes-monetary-policy-transmission.htm) | Existing work uses richer data; distinguish the public contract-measurement contribution from replication of its causal results. |
| [Large Language Models: An Applied Econometric Framework](https://www.nber.org/papers/w33344) | Account for extraction error when estimating economic relationships. |

## Python and acquisition documentation

- [SEC automated access and fair-use guidance](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data)
- [Python documentation](https://docs.python.org/3/)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [DuckDB Python client](https://duckdb.org/docs/stable/clients/python/overview)
- [statsmodels](https://www.statsmodels.org/stable/index.html)
- [scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Sentence Transformers](https://sbert.net/)
- [Streamlit documentation](https://docs.streamlit.io/)

The SEC access page currently states a maximum of 10 requests/second and requires a declared User-Agent. This design uses a conservative default of 2 requests/second across a shared collector, caching, retries and bulk downloads. Recheck the rule before running; do not work around access denials.

The dependency list is an initial Python environment proposal. Resolve and test compatible versions for the selected platform, then commit a reproducible lockfile with the first implementation release. Do not cite the dependency proposal as evidence that a full installation or application test has already passed.

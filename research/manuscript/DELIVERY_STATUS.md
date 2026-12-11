# GreenMind-AI research package status

## Manuscript

**Title:** Evidence Boundaries in a Multi-Cloud Cost and Carbon Forecasting Prototype: A Reproducibility and Trace-Evaluation Case Study

The manuscript is a general article-style draft, not yet formatted for a selected journal or conference. It reflects the previously provided author order: Dr. Vipin Kumar Jaiswal (corresponding author), Sunil Vishwakarma, Pratham Gupta, Rahul Jaiswal, and Raunit Bakshi. Venue-specific formatting, anonymization, and disclosure requirements remain to be checked.

## Evidence completed

- Synthetic seed-42 evaluation: 4,600 training rows, 1,152 test rows, and four purged forecast origins.
- Ten synthetic generator seeds (0--9): per-target means and sample standard deviations are reported as sensitivity to generated noise only.
- Azure Trace for Packing 2020, revision 1: official CC BY 4.0 release, one logical zone, 14 days, 5,559,800 request rows. The adapter validates schema and archive checksum and records provenance, coverage, split, software, source hashes, metrics, and output hashes.
- Azure task: 60-minute VM request-arrival count forecast, 1,068 training origins and 268 held-out forecasts. Gradient boosting MAE was 555.89 requests per 15-minute bin versus 612.99 for origin persistence in the single held-out period.
- The Azure trace does not supply measured utilization, billing, energy, emissions, or a geographic region. The external result does not validate the five original GreenMind-AI target heads or multi-cloud cost/carbon claims.
- Focused backend checks: `tests/test_ml.py` and `tests/test_copilot.py`, 14 passed.
- Frontend production build: passed. Vite reported a large-bundle advisory; `npm ci` also reported six dependency advisories. An automatic audit remediation attempt could not reach the registry advisory endpoint; no major dependency upgrades were applied.
- Manuscript PDF built with Tectonic and inspected after rendering.

## Limits and remaining author review

- The complete backend test suite, live cloud APIs/actions, billing reconciliation, energy measurement, user study, and recommendation outcomes were not evaluated.
- The Azure test uses one contiguous holdout from one logical zone; it does not establish cross-workload or cross-region generalization, and no significance test is claimed.
- The corrective branch is committed locally as `pratham/research-reproducibility`. A push was attempted, but this environment has no GitHub HTTPS credentials; the remote branch is not published. Authenticate GitHub and push the local revision before submission, then archive its immutable code/artifact revision.
- All authors should verify author order, affiliations, citations, implementation, results, and claims. Select a venue and apply its formatting, anonymity, ethics, and AI-disclosure policy.

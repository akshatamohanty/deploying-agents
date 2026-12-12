# Continuous Evaluation & Drift Detection Lab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/akshatamohanty/deploying-agents/blob/main/detecting-drift/ai_in_production_drift_workshop.ipynb)


A self-contained ~30-minute Python / Google Colab notebook ([`ai_in_production_drift_workshop.ipynb`](ai_in_production_drift_workshop.ipynb)) demonstrating why traditional APM (`200 OK`, latency) misses silent AI degradation—and how to catch, diagnose, and contain drift on **Google Cloud Document AI** and **BigQuery**.

## What the Experiment Covers
1. **Synthetic Passports (12 docs):** 6 clean baseline uploads, 3 redesigned Next-Gen Passports (swapped visual name layout), and 3 mobile camera uploads with flash glare across the MRZ.
2. **Zero-Label Invariants (100% traffic):** All 5 ICAO 9303 TD3 MRZ check digits + VIZ-vs-MRZ cross-consistency.
3. **Active Sampling & Simulated Human Review:** Routes low-confidence, failing-MRZ, inconsistent, and stratified audit samples to review; computes whitespace-token **Precision, Recall, and F1** strictly on reviewed records.
4. **Statistical Drift & Root-Cause Breakdown:** Confidence **PSI** + two-sample **KS test**, plus a segment breakdown by `capture_channel` and cohort (*upstream capture gate vs. model up-training*).
5. **Adapted Circuit Breaker & Retraining Export:** `CLOSED → DEGRADED → OPEN` state transitions and a labelled retraining dataset sketch.

## How to Run
- **Offline (default, zero setup):** Open [`ai_in_production_drift_workshop.ipynb`](ai_in_production_drift_workshop.ipynb) in Colab, keep `USE_LIVE_GCP = False`, and click **`Runtime → Run all`**.
- **Live Google Cloud (optional):** In Step `0.2`, enter your `GCP_PROJECT_ID` (with billing enabled), check `USE_LIVE_GCP = True`, and run. The notebook auto-creates a Document AI `OCR_PROCESSOR` (first 1,000 pages/month free) and BigQuery dataset (`id_extraction_workshop`), and falls back to Offline Mode automatically if any cloud call fails.
- **Cleanup:** Check `CONFIRM_CLEANUP = True` in Step `7.1` to delete the Document AI processor and BigQuery dataset when finished.

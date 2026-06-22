# Project 01 — Media A/B Test & Incrementality Framework

A config-driven, end-to-end A/B testing pipeline that measures the incremental impact of a digital marketing campaign — from experiment design through statistical significance reporting and shareable stakeholder outputs.

**Why this matters for a portfolio:** Directly mirrors Marketing Science work (media experimentation, incrementality). Covers the full analyst workflow: power analysis → testing → variance reduction → early stopping → segmentation → reporting.

---

## Folder Structure

```
project-AB-test-framework/
├── project_01_ab_test_framework.ipynb  # Main notebook (all logic)
├── ab_test_config.yaml                 # Centralised experiment configuration
├── ab_test_results.png                 # Conversion rate bar + revenue violin chart
├── cuped_results.png                   # CUPED before/after variance comparison
├── sequential_test.png                 # O'Brien-Fleming boundary chart
├── subgroup_analysis.png               # Forest plot by country, device, source
├── ab_test_report.html                 # Self-contained shareable HTML report
└── ab_test_report.pdf                  # Multi-page printable PDF report
```

---

## Environment

**Conda env:** `ab_test_env` (Python 3.12)

**Python packages** (all from standard channels — no BigQuery client required for default mode):
```bash
pip install pandas numpy scipy statsmodels matplotlib seaborn pyyaml
```

**Optional** — only if `USE_BIGQUERY = True`:
```bash
pip install google-cloud-bigquery
# then authenticate with a personal account (not work credentials):
gcloud auth application-default login --no-launch-browser
```

---

## Data

### Option A — Synthetic (default, no credentials needed)

Set `USE_BIGQUERY = False` in the Data Loading cell (this is the default).

The generator produces **12,000 users** with the exact same schema as the GA4 obfuscated dataset:

| Column | Description |
|---|---|
| `user_pseudo_id` | Unique user identifier |
| `event_date` | Date string `YYYYMMDD` |
| `traffic_source` | Acquisition source (google, bing, facebook…) |
| `traffic_medium` | Acquisition medium (cpc, organic, referral…) |
| `country` | User country |
| `device` | Device category (desktop, mobile, tablet) |
| `sessions` | Session count per user |
| `purchases` | Purchase count per user (binary in analysis) |
| `revenue` | Total revenue per user (USD) |

CPC users convert at ~1.8× the base rate to simulate a realistic ad-driven lift. Seeded with `np.random.default_rng(42)` for full reproducibility.

### Option B — BigQuery public dataset

Set `USE_BIGQUERY = True` and provide a `PERSONAL_PROJECT_ID`. The query targets:

```sql
bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*
-- Date range: 20201101 → 20210131
```

> **Do not use work/corporate GCP credentials** for personal projects. Authenticate with a personal Google account via `gcloud auth application-default login`.

---

## Notebook Sections

### Core Pipeline (Sections 1–6)

| Section | Description |
|---|---|
| **1 — Data Loading** | Toggle between synthetic and BigQuery loader |
| **2 — Power Analysis** | Computes required sample size for a given MDE, α, and power |
| **3 — Group Assignment** | `cpc` medium → test; all others → control. Balance check table |
| **4 — Statistical Testing** | Conversion rate z-test; revenue Mann-Whitney U test |
| **5 — Incrementality** | Absolute lift, relative lift, 95% confidence interval |
| **6 — Visualisation** | Conversion rate bar chart + revenue violin plot |

### Extended Analysis (Sections 8–13)

| Section | Feature | Key detail |
|---|---|---|
| **8 — YAML Config** | `ab_test_config.yaml` | Single source of truth for all parameters; propagates to all downstream sections |
| **9 — CUPED** | Variance reduction | Covariate: `sessions`. Reports variance reduction % and adjusted p-value |
| **10 — Sequential Testing** | O'Brien-Fleming boundary | 8 interim looks; detects safe early-stop opportunities |
| **11 — Subgroup Analysis** | Forest plot | Breakdown by `country`, `device`, `traffic_source`; min 30 users per group |
| **12 — HTML Report** | Shareable report | Self-contained (Base64 charts); no broken links; opens in any browser |
| **13 — PDF Report** | Printable archive | 5 pages: cover + KPIs, results, CUPED, sequential, subgroups |

---

## Config Reference (`ab_test_config.yaml`)

```yaml
experiment:
  name: Google Merch Store Media Test
  date_start: '20201101'
  date_end:   '20210131'
  table: bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_*

groups:
  test_medium:   cpc         # traffic_medium value that defines the test group
  control_label: control
  test_label:    test

metrics:
  primary:   conversion_rate
  secondary: revenue_per_user

stats:
  alpha:   0.05
  power:   0.80
  mde:     0.10    # minimum detectable effect (relative)
  n_looks: 8       # number of interim looks for sequential testing

subgroups: [country, device, traffic_source]

output:
  png:            ab_test_results.png
  cuped_png:      cuped_results.png
  sequential_png: sequential_test.png
  subgroup_png:   subgroup_analysis.png
  html:           ab_test_report.html
  pdf:            ab_test_report.pdf
```

Changing any value here automatically propagates to CUPED, sequential testing, subgroup analysis, and both report outputs.

---

## Statistical Methods

### Power Analysis
Uses `statsmodels.TTestIndPower` to solve for required sample size given effect size (Cohen's d), α, and desired power (1−β).

### Group Assignment
Traffic medium `cpc` → test group (paid ad exposure proxy). In a real experiment this would come from the campaign targeting or randomisation system.

### Statistical Tests

| Metric | Test | Why |
|---|---|---|
| Conversion rate | Proportions z-test | Binary outcome, large sample |
| Revenue per user | Mann-Whitney U | Non-normal revenue distribution |

### CUPED

$$Y_{\text{CUPED}} = Y - \theta \cdot (X - \bar{X}), \quad \theta = \frac{\text{Cov}(Y,X)}{\text{Var}(X)}$$

Covariate X = `sessions`. Lower variance → tighter confidence intervals → more power at the same sample size.

### Sequential Testing (O'Brien-Fleming)

$$\alpha_{\text{spend}}(t) = 2\left(1 - \Phi\!\left(\frac{z_{\alpha/2}}{\sqrt{t}}\right)\right), \quad t = \frac{\text{look } k}{K}$$

Very conservative at early looks, converges to α at the final look. Protects against inflated Type I error from peeking.

---

## Output Files

| File | Description |
|---|---|
| `ab_test_results.png` | Conversion rate comparison + revenue distribution |
| `cuped_results.png` | Before/after CUPED violin plots |
| `sequential_test.png` | p-value vs O'Brien-Fleming boundary across looks |
| `subgroup_analysis.png` | Forest plot — relative lift by segment |
| `ab_test_report.html` | Self-contained HTML report (all charts embedded as Base64) |
| `ab_test_report.pdf` | 5-page PDF: cover, results, CUPED, sequential, subgroups |

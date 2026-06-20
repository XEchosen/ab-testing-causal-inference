# A/B Testing & Causal Inference

Designing and evaluating an advertising A/B test in **R** — from a controlled simulation that validates the methodology, to real marketing data where I measure lift, test significance, and check whether the result clears a **business** threshold (not just a statistical one).

> Part of my data-analysis portfolio. Applied Informatics student targeting a **Business Analyst** role — this project shows experimentation, hypothesis testing, and the judgment to separate *statistically* significant from *commercially* meaningful.

## The Question

Does a new ad campaign genuinely increase conversions versus a public-service-announcement (PSA) control — and is the increase large enough to matter for the business?

## Two-Part Design

**Part A — Simulation (ground truth).** I generate 16,000 users with known conversion rates (8% control vs 10% treatment) to validate the whole testing pipeline against a known answer: summary stats, confidence intervals, `prop.test`, a manual CI re-derivation, and a **power analysis** for required sample size.

**Part B — Real data (Kaggle Marketing A/B).** I apply the validated pipeline to real campaign data: a randomisation check (exposure by day of week), conversion-rate tests, per-day breakdown, and a final **business-significance** decision rule.

## Dataset

- **Source:** [Marketing A/B Testing — Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing)
- `marketing_AB.csv` (~588k rows): `test_group` (ad / psa), `converted`, exposure timing.

## Approach

**Stack:** R · `tidyverse` · `pwr` (power analysis) · `broom` · `MatchIt` (causal/confounding) · `janitor`

- Two-proportion z-test (`prop.test`) + manual pooled-SE confidence interval
- Power analysis (`pwr.2p.test`) to size the experiment for 80% power
- Pre-registered **business threshold** (minimum 0.5% absolute lift) — decide on the *worst case* (lower CI bound), not the point estimate

## Key Findings

- **The ad campaign drove ~43% more conversions** (relative lift) vs the PSA control.
- The difference is **statistically significant** — the real sample was far larger than the power analysis required.
- **It passes the business test:** the 95% confidence interval lies *entirely* above the 0.5% threshold (worst-case improvement ≈ +0.6%). The campaign is recommended.
- The "ad" group beats control on almost every day of the week; **Monday** shows the largest gap.

**Why this matters:** a result can be statistically significant and commercially trivial. The decision rule here is built on the confidence interval's worst case against a pre-set business threshold — the way a real analyst defends a recommendation.

## Files

| File | Description |
|------|-------------|
| `ab-testing-causal-inference.Rmd` | Full analysis (simulation + real data) |
| `marketing_AB.csv` | Dataset (reads from repo root) |

## Reproduce

```r
# install.packages(c("tidyverse","pwr","broom","scales","janitor","MatchIt","rmarkdown"))
rmarkdown::render("ab-testing-causal-inference.Rmd")
```

## Author

**Christoforos Evangelopoulos** — Applied Informatics, University of Macedonia (Thessaloniki). Aspiring Business Analyst · R · SQL · Data Analysis.

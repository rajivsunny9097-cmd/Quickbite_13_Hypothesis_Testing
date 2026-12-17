# QuickBite Delivery Analytics

A compact, beginner-friendly statistics project demonstrating **13 hypothesis tests** using one reproducible synthetic food-delivery dataset (800 orders).

> **Data notice:** QuickBite is fictional. The CSV is synthetic and generated with NumPy/Pandas using random seed `42`. It must not be represented as real customer or company data.

## Project overview
The notebook explores delivery speed, routing improvements, customer segments, payment preferences, late-order proportions, and support-complaint rates. Each test states a business question, H0/H1, test selection, assumptions, statistic, p-value, alpha=0.05 decision, and a plain-English conclusion.

## Repository structure

```text
QuickBite_Delivery_Analytics/
├── README.md
├── requirements.txt
├── data/
│   └── quickbite_orders.csv
└── notebooks/
    └── QuickBite_13_Hypothesis_Tests.ipynb
```

## The 13 tests

| # | Test | Data type | Business question |
|---|---|---|---|
| 1 | One-sample Z-test | Continuous mean vs benchmark | Is mean delivery time above 32 minutes? |
| 2 | Two-sample Z-test | Continuous; 2 independent groups | Do new and returning customers have different delivery times? |
| 3 | Paired t-test | Continuous paired measurements | Does new routing reduce time for the same orders? |
| 4 | One-way ANOVA | Continuous; 3+ independent groups | Do mean delivery times differ by city? |
| 5 | Two-way ANOVA | Continuous outcome; 2 categorical factors | Do city and customer type affect delivery time, including interaction? |
| 6 | One-sample variance Chi-square | Continuous variance vs benchmark | Is delivery-time variance above 64 min²? |
| 7 | Two-sample F-test | Continuous variance; 2 groups | Is Bengaluru delivery-time variance greater than Pune's? |
| 8 | One-proportion Z-test | Binary categorical proportion | Is the late-order rate above 20%? |
| 9 | Two-proportion Z-test | Binary outcome; 2 groups | Is late-order rate higher for new customers? |
| 10 | Chi-square goodness-of-fit | One categorical variable | Are payment methods equally popular? |
| 11 | Chi-square association | Two categorical variables | Is customer type associated with order status? |
| 12 | One-sample Poisson rate | Count + exposure | Is complaint rate above 4 per 100 orders? |
| 13 | Two-sample Poisson rate | Counts + exposure in 2 groups | Is Mumbai's complaint rate higher than Pune's? |

**Source alignment:** The test list follows the three supplied classroom notebooks. The binomial probability example in the discrete-notes notebook is not counted as a separate hypothesis test.

## Which test should I use?

| Situation | Typical test |
|---|---|
| One continuous sample mean vs a benchmark; large sample | One-sample Z-test |
| Two independent continuous-group means; large samples | Two-sample Z-test |
| Same subjects/orders measured twice | Paired t-test |
| Compare means across 3 or more independent groups | One-way ANOVA |
| Continuous outcome with two categorical factors | Two-way ANOVA |
| One population variance vs a benchmark (normal population) | One-sample variance Chi-square |
| Compare two population variances (normal populations) | Two-sample F-test |
| One binary proportion vs a benchmark | One-proportion Z-test |
| Compare two independent binary proportions | Two-proportion Z-test |
| One categorical variable vs expected category shares | Chi-square goodness-of-fit |
| Association between two categorical variables | Chi-square test of association |
| One event count per exposure vs a benchmark rate | One-sample Poisson rate test |
| Compare event rates across two groups/exposures | Two-sample Poisson rate test |

### Quick decision flow

1. **Is the outcome continuous?**
   - One sample vs a target mean → one-sample Z (large sample) or one-sample t (small sample, unknown SD).
   - Two independent groups → two-sample Z/t.
   - Same units measured before/after → paired t-test.
   - Three or more groups → one-way ANOVA.
   - Two categorical factors → two-way ANOVA.
   - Question is about spread/variance → variance Chi-square (one sample) or F-test (two samples).
2. **Is the outcome categorical?**
   - One proportion vs target → one-proportion Z-test.
   - Two proportions → two-proportion Z-test.
   - One categorical variable vs expected distribution → Chi-square goodness-of-fit.
   - Two categorical variables → Chi-square association.
3. **Is the outcome an event count with exposure?**
   - One rate vs target → one-sample Poisson rate test.
   - Compare two rates → two-sample Poisson rate test.
4. **Check assumptions before trusting the p-value.** If expected counts are small, consider an exact method. If variance tests' normality assumptions are doubtful, use a more robust alternative.

## How to run

### 1. Clone or download the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd QuickBite_Delivery_Analytics
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

macOS/Linux:
```bash
source .venv/bin/activate
```

### 3. Install packages

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open `notebooks/QuickBite_13_Hypothesis_Tests.ipynb` and run all cells from top to bottom.

The notebook regenerates the CSV using seed 42 and saves it to `data/quickbite_orders.csv`. A copy of the generated CSV is also included in the repository for convenient inspection.

## Significance rule

This project uses `alpha = 0.05`:
- p-value < 0.05 → reject H0.
- p-value >= 0.05 → fail to reject H0.

Failing to reject H0 does not prove that H0 is true. Statistical significance also does not imply practical importance.

## Key findings (seed 42, 800 generated orders)

The notebook was run end-to-end against the included generated data. At alpha = 0.05, the results include both significant and non-significant findings:

- Average delivery time was **34.62 minutes**, significantly above the 32-minute target.
- The paired routing comparison showed an average reduction of about **4.03 minutes** (statistically significant in this synthetic scenario).
- City mean delivery times differed (one-way ANOVA p < 0.001).
- The one-sample variance test did **not** find evidence that delivery-time variance exceeded 64 min².
- The Bengaluru-vs-Pune F-test did **not** find evidence that Bengaluru's variance was higher.
- The late-order rate was about **39.6%**, significantly above the 20% benchmark.
- New customers had a higher late-order rate than returning customers in this generated sample.
- Payment methods were not equally represented; customer type and order status were associated.
- Support-complaint rate was about **5.5 per 100 orders**; the one-sample Poisson test found it above the 4-per-100 benchmark. Mumbai's complaint rate was higher than Pune's in this generated sample.
- In two-way ANOVA, city and customer type had significant main effects, while their interaction was not significant (p ≈ 0.458).

These are deliberately synthetic teaching results, not real operational findings. Re-run the notebook to reproduce them from the fixed seed.

## Tools
- Python
- NumPy
- Pandas
- SciPy
- Statsmodels
- Matplotlib
- Jupyter Notebook

## Suggested repository metadata

**Repository name:** `quickbite-delivery-analytics`

**Description:** `A beginner-friendly Python project demonstrating 13 statistical hypothesis tests on a reproducible synthetic food-delivery dataset.`

**Topics:** `python`, `statistics`, `hypothesis-testing`, `data-analytics`, `scipy`, `statsmodels`, `pandas`, `numpy`, `jupyter-notebook`, `anova`, `chi-square`, `poisson`

## Limitations
- Synthetic data is designed for learning and does not represent a real delivery business.
- Z-tests are large-sample approximations; paired t-test and ANOVA have their own assumptions.
- Classical variance tests assume normally distributed populations and can be sensitive to departures from normality.
- Multiple tests increase the chance of false positives. For formal business decisions, consider a multiple-testing correction and report effect sizes/confidence intervals.

# Harshita: Data Analyst Internship Portfolio

ApexPlanet Software Pvt. Ltd. | 60-day Data Analytics internship | Python, SQL, Pandas, SciPy, Chart.js, PowerPoint

One dataset (1,000 sales orders, Jan 2025 to Jan 2026, Rs 139.4M revenue), taken from raw file to business story in five tasks.

**Portfolio site:** `https://<your-username>.github.io/Harshita-DataAnalyst-Internship-Portfolio/` (turn on in Settings > Pages, branch `main`, folder `/docs`)

## The four projects

| # | Project | What I did | Repo |
|---|---|---|---|
| 1 | Data Immersion and Wrangling | Data dictionary, quality profiling, cleaning script, analysis-ready CSV (1,000 rows, 24 columns) | [Task 1 repo link] |
| 2 | EDA and Business Intelligence | Statistics, 11 charts, 7 SQL business queries (CTEs, window functions), statistical tests, dashboard mock-up | [Task 2 repo link] |
| 3 | Deep-Dive and Interactive Dashboard | 5 KPIs, order segmentation, interactive Chart.js dashboard | [Task 3 repo link] |
| 4 | Data Storytelling and Statistical Validation | Data story, 11-slide deck, hypothesis test with confidence interval, Holm correction | [Task 4 repo link] |

Final deck: [`deck/`](deck/) (export from Task 4). Key learnings: [`KEY_LEARNINGS.md`](KEY_LEARNINGS.md).

## The story in five lines

1. The data was clean enough to use, but Order_ID collisions, missing ages and repeated customer IDs had to be found and documented (Task 1).
2. Order value depends on price and quantity; age, gender, city and weekday show no significant effect (Task 2).
3. Premium Bulk orders are 24.2% of orders but 52.5% of revenue (Task 3).
4. Q3 looked weak: Rs 128,163 average order vs Rs 142,764, p = 0.081, 95% CI includes zero. Suggestive, not conclusive (Task 4).
5. After correcting for seven tests, none is significant, so the honest recommendation is to monitor Premium Bulk and re-test with Q1 2026 data.

## Skills shown

Data cleaning and profiling, SQL (joins, CTEs, window functions), exploratory analysis, KPI design, segmentation, interactive dashboards, hypothesis testing (Welch t-test, chi-squared, Mann-Whitney, permutation, bootstrap, Holm correction, power analysis), data storytelling.

## Honest notes

The dataset looks simulated, so the value of this work is the method, not the business findings. The Q3 and Mobile patterns were found after looking at the data, so they are treated as exploratory. Cohort and funnel analysis were not possible with this data (no repeat customers, no funnel steps).

## Folder layout

```
README.md            this page
KEY_LEARNINGS.md     lessons from the internship
deck/                final presentation deck (add your export here)
docs/                GitHub Pages site (index.html and assets)
linkedin_reflection_post.md
linkedin_video_script.md
```

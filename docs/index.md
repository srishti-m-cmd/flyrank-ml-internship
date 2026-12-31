# Content Refresh Opportunity Scoring Using Search Performance Data

## Abstract

This study investigates how search performance data can help prioritize website content for review and updating. It uses the FlyRank internship warehouse, combining historical search and website performance data from January to March 2026 with later performance from April to June 2026. A machine learning regression model was trained using historical page-level signals and evaluated using a client-grouped train-test split. The model achieved an MAE of 6.65, while the historical-click baseline achieved a lower MAE of 6.14. A separate priority score was developed to rank content refresh opportunities using impressions, click-through rate and average search position.

## 1. Introduction

SEO teams manage many content pages and need to decide which pages should be reviewed first.

This project develops a data-driven content refresh prioritization approach to help editors identify pages that may deserve attention.

The system provides decision support and does not guarantee improved Google rankings or traffic.

## 2. Data

The project uses the FlyRank internship warehouse accessed through Hugging Face and DuckDB.

Two tables were used:

- `fact_content_daily_performance`: daily search and website performance.
- `dim_content`: content characteristics and optimization information.

The historical performance window was January–March 2026. The evaluation window was April–June 2026.

The historical dataset contained 349,411 page records. The future dataset contained 409,326 page records. Matching produced 331,445 records with data in both periods and 17,966 historical records without a matching future record.

Features included impressions, clicks, average search position, sessions and pageviews.

Client and content identifiers are hashed. No raw URLs, private queries or client identities are published.

## 3. Methodology

Historical page-level performance was aggregated for January–March 2026. Later performance from April–June 2026 was kept separate for evaluation.

A regression model was trained to estimate future clicks using historical impressions, clicks, average position, sessions, pageviews and click-through rate.

A GroupShuffleSplit strategy was used to separate training and test data by client.

A historical-click baseline was used for comparison.

A separate content refresh priority score was calculated using historical impressions, click-through rate and average position. Pages with at least 100 impressions and average positions between 5 and 30 were considered for the recommendation list.

## 4. Results

The model evaluation produced the following results:

| Metric | Result |
|---|---:|
| Model MAE | 6.65 |
| Baseline MAE | 6.14 |
| Model RMSE | 97.72 |
| Model R² | 0.192 |

The baseline achieved lower MAE than the machine learning model. Therefore, the model did not outperform the baseline in this experiment.

The separate priority scoring approach generated a ranked list of 20 content refresh opportunities.

## 5. Limitations

- The model did not outperform the historical-click baseline.
- Missing analytics data may affect the evaluation.
- Search performance can change due to external factors.
- The priority score is a heuristic, not a proven prediction of improvement.
- The analysis does not establish that updating content causes better rankings or traffic.

The results should be interpreted as directional decision-support insights.

## 6. Ranked Recommendations

The project produces a top-20 list of content refresh opportunities.

The priority score considers:

1. Historical search impressions.
2. Click-through rate.
3. Average search position.

Suggested editorial actions include reviewing page titles, improving content relevance, updating outdated information and checking search intent.

SEO teams should review recommendations before making changes.

## 7. Reproducibility and Artifacts

The analysis was performed using Python, DuckDB, Pandas, Matplotlib and Scikit-learn.

The capstone notebook and supporting assignment notebooks are available in the public GitHub repository.

**Repository:** https://github.com/srishti-m-cmd/flyrank-ml-internship

## Acknowledgments and Data Credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai).

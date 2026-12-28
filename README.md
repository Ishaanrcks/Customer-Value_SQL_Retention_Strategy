# Decoding Customer Value: A SQL-Driven Retention Strategy

Customer segmentation and promo-dependency analysis for a direct-to-consumer fashion brand, built with Python and SQL.

> **About this project:** the problem statement and dataset are from the **Consulting & Analytics Club, IIT Guwahati**, part of **Summer Projects '26**. Our problem statement is **"Decoding Customer Value: A SQL-Driven Retention Strategy"** (SQL | Consulting).
>
> The full brief is in [`docs/Problem_Statement.pdf`](docs/Problem_Statement.pdf), and the **original dataset link is in its "Dataset" section on page 2**. A copy of the dataset is included here as [`Dataset.csv`](Dataset.csv).

---

## The problem

An online-only US fashion brand has data on about 3,900 customers and runs a discount program, but has never looked at its customers beyond surface-level sales. The brief asks one central question:

> *Is the business building a loyal customer base, or is it reliant on continuous promotional activity? And what should it do under either scenario?*

There is no loyalty score, no churn label and no timestamps in the data, so loyalty has to be **defined, not declared**: at least two competing definitions, tested against each other, with every segment label traceable to a clear rule.

## Key findings

- **42.7% of revenue goes through discounts** ($99,411 of $233,081), from 43% of customers.
- **Promotions show no measurable effect.** Among comparable customers (men only, because women never use promos in this data), promo users and full-price buyers have the same spend, purchase frequency, tenure, satisfaction and loyalty rate. Every difference is statistically insignificant (p > 0.19).
- **Loyalty is best defined as "Habitual"**: 39+ past orders and buying at least monthly. These customers are 12.7% of the base but hold 21.4% of estimated annual value.
- **Value comes from purchase frequency.** The top 30% of customers produce 72.3% of annual value, and they differ from everyone else on how often they buy, not on demographics or promo use.
- **No geography, category or season shows a real signal** once tested properly (0 of 50 states significant after correction).
- **Women are the under-levered group:** 32% of customers, always full price, with the same ticket size as men.

## Recommendations

**1. Sunset blanket discounts in three controlled waves**

| Wave | Who | Customers | When |
|---|---|---|---|
| 1 | Loyal promo users (habitual buyers on discount) | 226 | Months 1 to 2, with a 20% holdout first |
| 2 | Subscribers: swap % off for free express shipping | 912 | Months 3 to 5 |
| 3 | Other promo users: keep codes for first orders and win-backs only | 539 | Months 6 to 9 |

At an assumed 20% discount depth and 50% gross margin, this recovers about **$434k a year**, and stays profitable unless a wave loses more than **40% of its volume**.

**2. Target the ideal customer by behaviour, not demographics:** people who buy monthly or more with 39+ past orders. Grow them through purchase cadence (replenishment and new-drop nudges, lookalikes from first-party data).

## How we solved it

1. **Audit and clean:** found that the two promo columns are identical and that promo use is fully tied to gender and subscription.
2. **Engineer features:** dependency score, value tier, satisfaction flag, tenure band, commercial segment, age band.
3. **Define loyalty:** built two competing definitions and chose one on evidence (revenue, bias and logic tests).
4. **Test the promos:** compared promo users with full-price buyers within men only.
5. **SQL query layer:** queries answering all 5 key questions and the 3 scope questions.
6. **Statistical validation:** 16 significance tests, including a corrected test across all 50 states.
7. **Retention playbook:** promo sunset plan plus ideal customer profile.

The full walkthrough, with every table and number, is in **[SOLUTION.md](SOLUTION.md)**. For the short version, see the 13-slide **[presentation deck](docs/Presentation.pdf)**.

## Repository structure

```
.
|-- README.md                          you are here
|-- SOLUTION.md                        full write-up: problem, data, every analysis, roadmap
|-- customer_value_analysis.ipynb      the analysis notebook (Python + SQL)
|-- Dataset.csv                        dataset provided with the problem statement
|-- docs/
|   |-- Presentation.pdf               13-slide summary deck
|   `-- Problem_Statement.pdf          our problem statement (dataset link on page 2)
`-- outputs/
    `-- cleaned_customer_features.csv  cleaned data with all engineered features
```

## Deliverables

| Deliverable from the brief | Where to find it |
|---|---|
| Cleaned dataset + engineered features | Notebook sections 1 to 3, `outputs/cleaned_customer_features.csv` |
| Two competing loyalty definitions | Notebook section 4 |
| SQL segmentation queries | Notebook section 6 |
| Promo sunset plan + ideal customer profile | Notebook section 8 |
| One-page executive summary | Notebook section 0 |
| Presentation deck | `docs/Presentation.pdf` |

## How to run

Requires Python 3.10 or newer.

```bash
pip install pandas numpy scipy matplotlib jupyter
jupyter notebook customer_value_analysis.ipynb
```

Then choose **Run All**. The notebook reads `Dataset.csv` from this folder, builds an in-memory SQLite database (no setup needed) and writes the cleaned data to `outputs/`.

## Limitations

- **No timestamps**, so retention is measured with tenure proxies rather than real churn.
- **No cost data**, so margin impact rests on stated assumptions (discount depth and a 50% gross margin), which can be changed in one line of the notebook.
- **Promo use is tied to gender and subscription** in the data, so the promo effect is measured within men only. That's why the sunset plan starts with a randomised holdout.

## Acknowledgements

Problem statement and dataset by the **Consulting & Analytics Club, IIT Guwahati** (Summer Projects '26).

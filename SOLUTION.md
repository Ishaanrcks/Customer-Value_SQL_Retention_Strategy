# Decoding Customer Value: How We Solved It

This document walks through the whole project from start to finish: what the problem statement asks for, what the data looks like, every analysis we ran, what we found, and how it all comes together into a retention strategy. All numbers here come straight from the notebook `customer_value_analysis.ipynb`, so anything you read below can be reproduced by running it.

> **Source:** the problem statement and dataset come from the **Consulting & Analytics Club, IIT Guwahati**, as part of **Summer Projects '26**. Our problem statement is **"Decoding Customer Value: A SQL-Driven Retention Strategy"** (tagged SQL | Consulting); the full brief is in [`docs/Problem_Statement.pdf`](docs/Problem_Statement.pdf). The original dataset link is in the "Dataset" section on page 2 of that PDF, and a copy is included here as `Dataset.csv`.

> Scope note: the Power BI dashboard is not covered in this document. Everything else in the problem statement is.

---

## Table of contents

1. [What the problem statement is asking](#1-what-the-problem-statement-is-asking)
2. [Understanding the data](#2-understanding-the-data)
3. [Our roadmap](#3-our-roadmap)
4. [Step 1: Data audit and cleaning](#4-step-1-data-audit-and-cleaning)
5. [Step 2: Feature engineering](#5-step-2-feature-engineering)
6. [Step 3: Defining loyalty (two competing definitions)](#6-step-3-defining-loyalty-two-competing-definitions)
7. [Step 4: Do promotions actually work?](#7-step-4-do-promotions-actually-work)
8. [Step 5: The SQL query layer](#8-step-5-the-sql-query-layer)
9. [Step 6: Statistical validation](#9-step-6-statistical-validation)
10. [Step 7: The retention playbook](#10-step-7-the-retention-playbook)
11. [Answers to every question in the PS](#11-answers-to-every-question-in-the-ps)
12. [Deliverables checklist](#12-deliverables-checklist)
13. [Limitations and assumptions](#13-limitations-and-assumptions)
14. [How to reproduce](#14-how-to-reproduce)

---

## 1. What the problem statement is asking

### The situation

A direct-to-consumer (D2C) fashion brand sells clothing, accessories, footwear and outerwear across the United States. It has no physical stores and no third-party retailers, so it owns every customer relationship. It has data on about 3,900 customers, runs a discount and promo program, accepts several payment methods and offers a range of shipping options.

The problem is simple to state: **the brand has data but no intelligence built on top of it.** Marketing and product decisions are being made on gut feel. The founders want to stop running promotions reactively and build something deliberate.

### The core question

> Using only transactional and behavioral data, can the brand identify what its most valuable customers look like, measure how much of its current revenue depends on promotions, and build a data-backed retention strategy that reduces discount dependency without hurting sales?

And the one strategic question the whole project must answer:

> **"Is the business successfully building a loyal customer base, or is it reliant on continuous promotional activity? And what should it do under either scenario?"**

### The five key questions

1. Who are the genuinely loyal customers vs. those who only buy when there is a discount?
2. What behavioral patterns today predict high customer value over time?
3. Which geographies and demographics are commercially under-levered?
4. How should the brand restructure its promotional strategy to protect margins without losing volume?
5. What does the brand's ideal customer profile look like, and how can it acquire more of them?

### The scope, broken into parts

| Part | What it asks for |
|---|---|
| **Python: data prep and feature engineering** | Clean the data and build customer-level metrics. The catch: you are *not told* which metrics to build. You have to choose, and explain why each one leads to a business decision. |
| **SQL: segmentation and analysis** | A query layer that answers: what separates high-value from low-value customers; which seasons and categories go with low-tenure vs. high-tenure customers; which geographies show organic demand vs. discount-driven volume. |
| **Retention playbook** | A **promo sunset plan** (which segment, what trigger, what timeline, what metric, what margin impact; "reduce discounts" is explicitly not acceptable) and an **ideal customer profile** specific enough for a marketing team to use today. Every recommendation must state its trade-off. |
| **Executive summary** | One page, maximum. |

### The rules that make this hard

The PS calls this "the central analytical challenge", and it's where most of the marks are:

- **The dataset has no loyalty score, no churn label and no timestamps.** Every concept has to be built from the columns that exist.
- **Loyalty must be defined, not declared.** We have to build **at least two competing definitions**, test both, and argue for one using internal consistency, correlation with revenue, or predictive logic, never intuition.
- **Every segment claim must be traceable.** A label like "high value" or "at risk" only counts if it maps to a specific, stated rule on specific columns.

---

## 2. Understanding the data

### Overview

- **3,900 rows, 18 columns.** One row per customer (every `Customer ID` is unique), so this is a customer-level snapshot, not a transaction log.
- **Only one column has missing values:** `Review Rating` (37 rows).
- No duplicate rows.

### Column by column

| Column | Type | What's in it |
|---|---|---|
| `Customer ID` | ID | 1 to 3,900, all unique |
| `Age` | Number | 18 to 70, mean 44 |
| `Gender` | Category | Male 2,652 (68%), Female 1,248 (32%) |
| `Item Purchased` | Category | 25 items (Blouse, Pants, Jewelry, Shirt, Dress, ...) |
| `Category` | Category | Clothing 1,737, Accessories 1,240, Footwear 599, Outerwear 324 |
| `Purchase Amount (USD)` | Number | $20 to $100, mean $59.76 |
| `Location` | Category | All 50 US states, 63 to 96 customers each |
| `Size` | Category | M 1,755, L 1,053, S 663, XL 429 |
| `Color` | Category | 25 colours |
| `Season` | Category | Spring 999, Fall 975, Winter 971, Summer 955 |
| `Review Rating` | Number | 2.5 to 5.0, mean 3.75, 37 missing |
| `Subscription Status` | Yes/No | Yes 1,053 (27%), No 2,847 |
| `Shipping Type` | Category | 6 types, roughly equal (Free, Standard, Store Pickup, Next Day Air, Express, 2-Day) |
| `Discount Applied` | Yes/No | Yes 1,677, No 2,223 |
| `Promo Code Used` | Yes/No | Yes 1,677, No 2,223 |
| `Previous Purchases` | Number | 1 to 50, mean 25.4. Our only tenure signal. |
| `Payment Method` | Category | 6 methods, roughly equal (PayPal, Credit Card, Cash, Debit Card, Venmo, Bank Transfer) |
| `Frequency of Purchases` | Category | 7 labels: Weekly, Bi-Weekly, Fortnightly, Monthly, Quarterly, Every 3 Months, Annually |

### What the data does NOT have

This matters because it rules out whole families of analysis:

- **No dates of any kind.** No recency, no cohorts, no churn curves, no time trends.
- **No cost, margin or discount-depth fields.** We can't compute real profit; any margin figure needs a stated assumption.
- **No order history.** Each customer has one recorded purchase plus summary fields (`Previous Purchases`, `Frequency of Purchases`).

### Quirks we discovered (and why they matter)

These weren't mentioned anywhere in the PS. We found them during the audit, and they changed how we did the rest of the analysis.

**1. `Discount Applied` and `Promo Code Used` are the exact same column.**

| | Promo = No | Promo = Yes |
|---|---|---|
| **Discount = No** | 2,223 | 0 |
| **Discount = Yes** | 0 | 1,677 |

Not a single customer has one without the other. So "promo dependency" can only ever be yes or no per customer. There's no way to grade it on a scale.

**2. Promo use is completely tied to gender and subscription.**

- **0 of 1,248 women** ever used a promo.
- **1,053 of 1,053 subscribers** used a promo.
- **There are no female subscribers at all.**

This is the most important thing in the dataset. If you naively compare promo users with non-promo users across everyone, you're really comparing mostly men with a lot of women, and any difference could just be a gender difference. **The only fair comparison is within men**, where both promo users (1,677) and full-price buyers (975) exist. We do every promo test that way.

**3. The file is sorted in blocks.** Promo users are Customer IDs 1 to 1,677, subscribers are 1 to 1,053, and women are 2,653 to 3,900. This looks like how the data was generated, so we never use `Customer ID` as a feature.

**4. The numeric variables don't relate to each other.** Spend, previous purchases, purchase frequency, rating and age are statistically independent (every Spearman p-value is above 0.06). The data looks synthetic. Practically, clustering or machine-learning segmentation would only find noise, so we deliberately use simple, traceable rules instead.

**5. All 37 missing ratings belong to men.** Small, but we flag them rather than hide them (see Step 1).

---

## 3. Our roadmap

This is the order we worked in, and each step feeds the next:

```
 1. Audit and clean the data
    -> found the identical promo columns and the gender/subscription confound
 2. Engineer features that each answer a business question
    -> dependency score, value tier, satisfaction flag, tenure band, segments
 3. Build two loyalty definitions and test them against each other
    -> chose "Habitual" (Def A) on evidence
 4. Test whether promotions actually change behaviour (within men only)
    -> they don't, yet they carry 42.7% of revenue
 5. Build the SQL query layer for every PS question
 6. Statistically validate every segment claim
    -> geography, category, season and demographics show no real signal
 7. Turn it into a playbook
    -> 3-wave promo sunset plan + behaviour-based ideal customer profile
 8. Write the one-page executive summary
```

---

## 4. Step 1: Data audit and cleaning

**What we did**

- Confirmed one row per customer and no duplicates.
- Standardised column names (`Purchase Amount (USD)` becomes `Purchase_Amount_USD`, spaces become underscores) so they work in SQL.
- Filled the 37 missing ratings with the median (3.8), **and added a `rating_imputed` flag** so we always know which ratings are real.
- Ran the structural crosstabs that uncovered the quirks in Section 2.

**Why the flag matters:** without it, a made-up rating could quietly count as a "satisfied customer" later. With it, imputed rows are excluded from the satisfaction flag. As it happens, 3.8 is below our 4.0 satisfaction cut-off anyway, so it couldn't create false positives, but the flag makes that guarantee explicit.

---

## 5. Step 2: Feature engineering

The PS says every feature should "answer a question the brand actually cares about." Here's each one we built and the question behind it:

| Feature | How it's built | The question it answers |
|---|---|---|
| `promo_dependent` (**dependency score**) | 1 if the customer used a discount/promo, else 0 | Who needs a discount to buy? It's binary because both promo columns are identical, so a finer score would be fake precision. |
| `purchases_per_year` | Frequency label converted to a number (Weekly = 52, Bi-Weekly/Fortnightly = 26, Monthly = 12, Quarterly/Every 3 Months = 4, Annually = 1) | How often does this customer come back? |
| `est_annual_value` | `Purchase_Amount_USD x purchases_per_year` | What is this customer worth per year? Ticket size alone misses how often someone buys. |
| `value_tier` (**value tier**) | Rank by `est_annual_value`: Bronze = bottom 40%, Silver = 40 to 70%, Gold = 70 to 90%, Platinum = top 10% | How concentrated is value? This is the customer pyramid. |
| `satisfied` (**satisfaction flag**) | Rating of 4.0 or higher, and the rating is real (not imputed) | Who is a genuinely happy customer? |
| `tenure_band` | `Previous_Purchases` split at its quartiles: New (1 to 12), Developing (13 to 25), Established (26 to 38), Veteran (39 to 50) | Is this an entry-level customer or a retained one? It's our tenure proxy, since there are no dates. |
| `commercial_segment` | Subscriber / Non-subscriber promo user / Organic (no promo) | The three groups the brand can actually treat differently in a promo policy. |
| `age_band` | 18 to 29, 30 to 44, 45 to 59, 60 to 70 | A demographic unit for targeting and the under-levered analysis. |

**A note on the frequency labels:** we checked whether they're reliable. All seven labels have roughly the same number of customers (539 to 584), and "Quarterly" and "Every 3 Months" mean the same thing, as do "Bi-Weekly" and "Fortnightly", so we map each pair to the same number.

---

## 6. Step 3: Defining loyalty (two competing definitions)

This is the heart of the PS. We built two definitions using different variable combinations:

- **Def A, "Habitual":** more than 38 previous purchases (top 25%) **and** buys at least monthly. *Loyalty = sustained repeat behaviour.*
- **Def B, "Organic Advocate":** never uses a promo **and** rates 4.0 or above **and** more than 25 previous purchases (above median). *Loyalty = repeat + happy + full price.*

### How we tested them

We used the three tests the PS names, plus a bias check:

| Test | Def A: Habitual | Def B: Organic Advocate |
|---|---|---|
| Customers flagged | 495 (12.7%) | 482 (12.4%) |
| Share of estimated annual value | **21.4%** | 12.7% |
| **Internal consistency** (do its parts move together?) | rho = 0.005, p = 0.74 | rho = 0.035, p = 0.10 |
| **Correlation with revenue** (ticket size, which is outside both definitions) | r = -0.007, p = 0.66 | r = 0.030, p = 0.06 |
| **Bias:** % female (base is 32.0%) | 29.7% | **53.5%** |
| **Bias:** % subscribers (base is 27.0%) | 28.5% | **0.0%** |
| **Predictive logic:** can it test "do promos build loyalty?" | Yes | **No** |

The two definitions barely overlap (Jaccard similarity = 0.151), so they really are picking out different people.

### Why we chose Def A

- **Internal consistency is a tie.** In both definitions the parts are statistically unrelated. Neither is a tight construct, and we say so honestly.
- **Revenue favours Def A.** Neither definition predicts ticket size. But Def A customers hold 21.4% of annual value while being only 12.7% of customers, nearly 1.7 times their fair share. Def B customers are worth exactly average. (Part of Def A's edge is mechanical, since frequency feeds both Def A and annual value, and we flag that in the notebook.)
- **Def B is biased.** Because "never uses a promo" is really a proxy for "is a woman or a non-subscriber" (Section 2), Def B ends up 53.5% female with zero subscribers. It's measuring demographics, not loyalty. Def A mirrors the base almost exactly.
- **The deciding reason: Def B makes the central question circular.** The PS wants to know whether promotions build loyalty. Def B *excludes promo users by definition*, so under Def B, promo users can never be loyal. That's a conclusion baked into the definition, not a finding. Def A leaves promo status out, so we can actually test the question.

---

## 7. Step 4: Do promotions actually work?

This step directly answers the PS's central question.

### How much revenue depends on promotions?

| Metric | Value |
|---|---|
| Customers who used a promo | 43.0% |
| **Revenue from promo purchases** | **42.7%** ($99,411 of $233,081) |
| Estimated annual value from promo customers | 42.8% |

### Do promo users behave any better?

We compared promo users with full-price buyers **among men only**, to remove the gender confound:

| Metric (men only) | Promo users (1,677) | Full price (975) | p-value |
|---|---|---|---|
| Average ticket | $59.28 | $59.98 | 0.462 |
| Purchases per year | 17.56 | 17.23 | 0.504 |
| Previous purchases (tenure) | 25.74 | 25.65 | 0.881 |
| Average rating | 3.74 | 3.78 | 0.194 |
| Estimated annual value | $1,035 | $1,044 | 0.690 |
| Loyalty rate (Def A) | 13.5% | 12.5% | 0.516 |
| Satisfaction rate | 41.3% | 43.2% | 0.356 |

**Not one of these differences is statistically meaningful.** Promo users don't spend more, don't come back more often, don't stay longer, aren't happier and aren't more loyal.

### What this means

Nearly half the brand's revenue goes through discounted purchases, and those purchases look identical to full-price ones. **The promo program is not building loyalty; it's giving away margin on sales that would very likely happen anyway.** This is the evidence behind the sunset plan in Step 7.

---

## 8. Step 5: The SQL query layer

All the engineered features are loaded into a SQLite table called `customers`. Each query below answers a specific PS question.

### Query 1: Loyal customers vs. discount-only buyers (Key Question 1)

| Segment | Loyalty | Customers | Avg ticket | Avg annual value | % of total value |
|---|---|---|---|---|---|
| Organic (no promo) | Loyal | 269 | $59.83 | $1,751 | 11.6% |
| Organic (no promo) | Not loyal | 1,954 | $60.17 | $944 | 45.5% |
| Subscriber (always promo) | Loyal | 141 | $58.12 | $1,726 | 6.0% |
| Subscriber (always promo) | Not loyal | 912 | $59.70 | $959 | 21.6% |
| Non-subscriber promo user | Loyal | 85 | $59.71 | $1,780 | 3.7% |
| Non-subscriber promo user | Not loyal | 539 | $58.80 | $866 | 11.5% |

**What we found:** every segment has a loyal core of about the same relative size (12.1% to 13.6%). Loyal customers are worth almost twice as much a year as non-loyal ones, regardless of segment. The 226 loyal customers who still get discounts (141 + 85) are buying habitually anyway, which makes them the first group to stop discounting.

### Query 2: What separates high-value from low-value customers (Key Question 2, Scope Q1)

| Tier | Customers | % of value | Avg ticket | Purchases/yr | Prev. purchases | % promo | % subscriber | % satisfied |
|---|---|---|---|---|---|---|---|---|
| Platinum | 390 | 35.3% | $77.8 | 48.1 | 26.0 | 42.3% | 28.2% | 40.3% |
| Gold | 780 | 37.0% | $65.9 | 31.5 | 25.3 | 42.3% | 26.4% | 42.2% |
| Silver | 1,170 | 21.7% | $56.9 | 16.9 | 25.2 | 43.4% | 27.6% | 43.5% |
| Bronze | 1,560 | 6.1% | $54.3 | 3.2 | 25.3 | 43.2% | 26.5% | 41.0% |

**What we found:**
- **Value is very concentrated:** the top 30% of customers (Platinum + Gold) produce **72.3%** of estimated annual value.
- **High-value customers differ on two things only:** they buy far more often (48 vs. 3 times a year) and spend a bit more per order.
- **Everything else is flat across tiers:** promo use, subscription, satisfaction, tenure and age are all about the same from Platinum to Bronze. High value is a *behaviour*, not a demographic, and it's not something discounts create.

We also checked which gender and age profiles show the strongest repeat behaviour. Loyalty rates range from 10.1% (women 45 to 59) to 14.4% (men 45 to 59), but this spread is not statistically significant (p = 0.114). No profile is a reliably stronger repeat buyer.

### Query 3: Seasons and categories vs. tenure (Scope Q2)

We looked at the tenure mix (share of New vs. Veteran customers) for every category and season combination, and at average previous purchases by item.

**What we found:**
- Category vs. tenure: **not significant** (p = 0.38).
- Season vs. tenure: **not significant** (p = 0.24).
- **There is no "entry-point" category and no "retention" category.** Every category attracts new and veteran customers in roughly the same proportions.
- At item level there's a weak signal (p = 0.043): Jeans (21.5 average previous purchases), Jacket (23.1) and Backpack (23.6) lean slightly newer, while Coat (26.8), Scarf (26.8) and Jewelry (28.9) lean slightly more established. It's a hint worth watching, not a basis for big decisions.

### Query 4: Organic vs. discount-driven geographies (Key Question 3, Scope Q3)

We built a state-level view: customers, revenue, average ticket, raw promo rate, **promo rate among men only** (to strip out gender mix), female share, and a "high spend / low promo" quadrant flag.

States in the "high spend, low promo" quadrant include Alaska, Arizona, Virginia, Michigan, Tennessee and New Mexico. But we then tested whether any of these are real (Step 6), and **none survive the test**. More on that below.

### Query 5: Under-levered demographics (Key Question 3)

| Gender | Age | % of customers | % of revenue | Avg ticket | % promo |
|---|---|---|---|---|---|
| Female | 18 to 29 | 7.1% | 7.3% | $61.82 | 0% |
| Female | 30 to 44 | 9.0% | 9.0% | $59.71 | 0% |
| Female | 45 to 59 | 9.7% | 9.5% | $58.85 | 0% |
| Female | 60 to 70 | 6.3% | 6.5% | $61.40 | 0% |
| Male | 18 to 29 | 15.5% | 15.4% | $59.54 | 63.3% |
| Male | 30 to 44 | 19.0% | 19.0% | $59.73 | 62.9% |
| Male | 45 to 59 | 19.6% | 19.7% | $59.97 | 63.1% |
| Male | 60 to 70 | 13.9% | 13.6% | $58.65 | 63.7% |

**What we found:** women are 32% of customers, **always pay full price**, and spend just as much per order as men. They're the brand's biggest group of organically acquired, full-margin customers and its clearest under-levered demographic. In every age band, revenue share matches customer share, so no age group is under-spending per head; the opportunity is in *reaching more* of the right people, not in squeezing more out of existing ones.

### Query 6: Where discounted revenue sits (Key Question 4)

| Segment | Customers | Revenue | % of revenue | Avg ticket | % loyal |
|---|---|---|---|---|---|
| Organic (no promo) | 2,223 | $133,670 | 57.3% | $60.13 | 12.1% |
| Subscriber (always promo) | 1,053 | $62,645 | 26.9% | $59.49 | 13.4% |
| Non-subscriber promo user | 624 | $36,766 | 15.8% | $58.92 | 13.6% |

By category, between 41.9% and 44.3% of revenue is discounted in every single category. **The promo program is blanket, not targeted.** Among men, discounted orders aren't consistently bigger either (Footwear is about $3 higher, but Outerwear and Accessories are lower). So the restructure should be based on **customer behaviour**, not product category.

### Query 7: Ideal customer profile lift (Key Question 5)

For every trait, we compared its share among loyal customers with its share in the whole base (the "lift"). A lift of 1.0 means "no different from average."

| Trait | Value | % of loyal | % of base | Lift |
|---|---|---|---|---|
| Category | Outerwear | 10.3% | 8.3% | 1.24 |
| Shipping | Standard | 19.4% | 16.8% | 1.16 |
| Season | Winter | 28.3% | 24.9% | 1.14 |
| Size | L | 29.7% | 27.0% | 1.10 |
| Age | 30 to 44 | 30.1% | 28.0% | 1.08 |
| Payment | Debit Card | 17.6% | 16.3% | 1.08 |
| Gender | Male | 70.3% | 68.0% | 1.03 |

These look like small lifts, but **none of them is statistically significant** (see Step 6). The only traits that clearly separate loyal customers are behavioural ones, covered in the ICP in Step 7.

---

## 9. Step 6: Statistical validation

The PS says every claim must be traceable. We went one step further and tested every one, so nothing rests on a number that might just be noise.

| Claim tested | Test | p-value | Real signal? |
|---|---|---|---|
| Category vs. tenure band | Chi-square | 0.377 | No |
| Season vs. tenure band | Chi-square | 0.237 | No |
| Previous purchases by item | Kruskal-Wallis | 0.043 | Weak yes |
| Ticket size by state | Kruskal-Wallis | 0.103 | No |
| Previous purchases by gender x age | Kruskal-Wallis | 0.114 | No |
| Loyalty vs. age band | Chi-square | 0.534 | No |
| Loyalty vs. category | Chi-square | 0.352 | No |
| Loyalty vs. season | Chi-square | 0.159 | No |
| Loyalty vs. payment method | Chi-square | 0.557 | No |
| Loyalty vs. shipping type | Chi-square | 0.097 | No |
| Loyalty vs. size | Chi-square | 0.210 | No |
| Loyalty vs. gender | Chi-square | 0.261 | No |
| Previous purchases vs. frequency | Spearman | 0.744 | No |
| Previous purchases vs. ticket size | Spearman | 0.604 | No |
| Rating vs. ticket size | Spearman | 0.065 | No |
| Age vs. ticket size | Spearman | 0.514 | No |

### The geography test, in detail

For each state we tested whether its share of full-price customers differs from the national rate, then corrected for testing 50 states at once (the Benjamini-Hochberg method, so we don't "find" a winner just by chance).

- **All customers:** smallest corrected p-value = 0.102, so **0 of 50 states** are significant.
- **Men only:** smallest corrected p-value = 0.998, so again **0 of 50**.
- **Why some states *look* organic:** a state's promo rate tracks its share of female customers very closely (rho = -0.62, p = 0.0000019). States with more women look "organic" only because women never use promos.

**Bottom line:** there is no state where the brand has genuine organic pull beyond what its gender mix explains. Geography shouldn't drive targeting or promo policy. That's a useful finding in its own right, because it stops the brand from wasting budget on an illusion.

---

## 10. Step 7: The retention playbook

### 10a. Promotional sunset plan

We split all 1,677 promo users into three waves, ordered from safest to riskiest. Every customer lands in exactly one wave.

| | **Wave 1: Loyal promo users** | **Wave 2: Subscribers** | **Wave 3: Other promo users** |
|---|---|---|---|
| **Who (exact rule)** | Uses promos AND more than 38 previous purchases AND buys at least monthly | Subscriber AND not already in Wave 1 | Non-subscriber AND uses promos AND not in Wave 1 |
| **Customers** | 226 | 912 | 539 |
| **Why them** | They already buy monthly with 39+ past orders. The discount pays for purchases that would happen anyway. | Every single subscriber gets a discount, so the subscription perk is purely price. Swapping it for a service perk keeps the subscription valuable. | Promo users show no lift in spend, frequency or loyalty compared with similar full-price buyers. |
| **Trigger** | Their next order once they meet the rule | Their subscription renewal date | When they reach their 2nd discounted order |
| **Action** | Remove the automatic code; offer early access to new drops instead | Replace the % discount with free express shipping and early access | Keep codes only for first orders and win-back campaigns |
| **Timeline** | Months 1 to 2 with a 20% randomised holdout; full rollout in month 3 if results hold | Months 3 to 5, at each renewal | Months 6 to 9 |
| **Metric to track** | Repeat order rate and average order value, holdout vs. control | Renewal rate (target: no drop of more than 3 points) | Promo revenue share (now 42.7%, target under 25%) with total revenue flat |
| **Kill switch** | Pause if the holdout's repeat rate falls past break-even | Pause if renewals fall more than 3 points | Pause if monthly revenue falls more than 5% for 2 months running |
| **The trade-off** | Some habitual buyers may be anchored to the discount and leave. The 20% holdout limits the exposure. | Subscribers who only valued the % off may cancel, and the shipping perk costs money, which eats part of the gain. | New customer acquisition could slow down, which is why first-order codes stay. |

### Margin impact

The data has no cost or discount-depth fields, so we state our assumptions openly and make them easy to change:

- We treat `Purchase Amount` as the price paid *after* discount. If the discount depth is *d*, the list price was `paid / (1 - d)`, and the discount given away was `paid x d / (1 - d)`.
- We assume a **50% gross margin**, typical for apparel. It's one constant in the notebook (`GROSS_MARGIN`), so the brand can plug in its real number.

**Estimated annual discount recovered:**

| Assumed discount depth | Wave 1 | Wave 2 | Wave 3 | **Total** |
|---|---|---|---|---|
| 10% | $43,845 | $97,162 | $51,886 | **$192,893** |
| 20% | $98,651 | $218,615 | $116,742 | **$434,008** |
| 30% | $169,116 | $374,769 | $200,130 | **$744,015** |

(These are based on *estimated annual* value, which annualises each customer's ticket by their purchase frequency.)

**How much volume can the brand afford to lose?** We worked out a simple break-even rule:

> **Break-even volume loss = discount depth / gross margin**

At a 20% discount and 50% margin, a wave can lose up to **40% of its volume** before profit drops. Here's the reasoning: with the discount, profit per unit of list-price revenue is `(margin - d)`; without it, profit is `(1 - loss) x margin`. Setting them equal gives `loss = d / margin`.

And Step 4 showed promo users buy *no more* than full-price customers, so the realistic volume loss should sit well below that threshold.

### 10b. Ideal customer profile (ICP)

| | **ICP (Habitual, Def A)** | Everyone else |
|---|---|---|
| Customers | 495 (12.7%) | 3,405 |
| Average ticket | $59.32 | $59.83 |
| Purchases per year | **29.4** | 15.7 |
| Previous purchases | **44.6** | 22.6 |
| Estimated annual value | **$1,748** | $936 |
| Satisfaction rate | 43% | 42% |
| Promo rate | 46% | 43% |
| Median age | 44 | 44 |

**The ICP, in words a marketing team can use today:**

- **Who they are:** customers who buy **at least once a month** and have **39 or more past orders**. They're 12.7% of customers but carry 21.4% of annual value, and each one is worth almost twice as much a year as everyone else.
- **What does NOT define them:** gender, age, category, season, payment method, shipping type and size all fail the significance test. They spend the same per order and are about as satisfied. **Targeting by demographics would be targeting noise.**
- **How to get more of them:**
  1. **Build lookalike audiences from the ICP list** (`def_A = 1` in `outputs/cleaned_customer_features.csv`) using behavioural signals like order frequency and repeat history.
  2. **Move existing customers up the cadence ladder.** Purchase frequency is the only lever that clearly tracks value, so nudge quarterly and annual buyers toward monthly with replenishment reminders and new-drop alerts.
  3. **Double down on full-price acquisition.** Women make up 32% of the base and were won and kept without a single discount. Whatever channels bring them in are worth studying and scaling.
- **The trade-off:** a behaviour-based ICP can't be targeted cold using demographics alone. It needs first-party data (email, CRM, order history). The good news is that a D2C brand already owns all of that.

---

## 11. Answers to every question in the PS

### The central question

> *"Is the business building a loyal customer base, or relying on continuous promotions?"*

**It's relying on promotions, and they aren't paying off.** 42.7% of revenue goes through discounts, yet among comparable customers, discounted buyers behave exactly like full-price buyers. A loyal core does exist (the 12.7% Habitual customers), but it formed **independently of promotions**: loyal customers are found at the same rate in every segment, discounted or not.

**What to do:** phase out promotions in three controlled waves (Step 7), protect margin, and put the money into growing purchase cadence and full-price acquisition.

### The five key questions

| # | Question | Our answer |
|---|---|---|
| 1 | Loyal vs. discount-only customers? | Loyalty = Habitual (39+ past orders, buys monthly or more): 495 customers. Loyalty rates are the same with or without promos (13.5% vs. 12.5% among men), so there's no "discount-only" type; promos just get attached to customers who'd buy anyway. |
| 2 | Behaviours that predict high value? | **Purchase frequency** above everything else (48 vs. 3 purchases/yr, Platinum vs. Bronze), then ticket size. Promo use, subscription, satisfaction, tenure and age don't predict value. |
| 3 | Under-levered geographies and demographics? | **No geography is genuinely under-levered** (0 of 50 states significant). **Women are** the under-levered demographic: 32% of customers, 100% full price, same ticket as men. |
| 4 | How to restructure promos? | Stop blanket discounting with the 3-wave sunset plan: ~$434k/yr recovered at a 20% discount, safe unless a wave loses more than 40% of its volume. |
| 5 | The ideal customer and how to get more? | Monthly-or-more buyers with 39+ orders. Acquire on behaviour and purchase cadence using first-party data, not demographics. |

### The three SQL scope questions

| Scope question | Our answer |
|---|---|
| What separates high-value from low-value customers? | Purchase frequency and ticket size only. Top 30% of customers = 72.3% of value. |
| Which seasons and categories go with low vs. high tenure? | None, statistically. A weak item-level hint: Jeans, Jacket and Backpack lean newer; Jewelry, Scarf and Coat lean more established. |
| Which geographies show organic demand vs. discount-driven volume? | None, once gender mix is controlled. Apparent "organic" states simply have more female customers. |

---

## 12. Deliverables checklist

| Deliverable (from the PS) | Status | Where |
|---|---|---|
| **Python:** cleaned dataset + engineered features (dependency score, value tier, satisfaction flag) | Done | Notebook sections 1 to 3; `outputs/cleaned_customer_features.csv` |
| **Loyalty:** two competing definitions, tested, one chosen | Done | Notebook section 4; this document Step 3 |
| **SQL:** segmentation queries answering all 5 key questions | Done | Notebook section 6; this document Step 5 |
| **Playbook:** promo sunset plan + ideal customer profile | Done | Notebook section 8; this document Step 7 |
| **Summary:** one-page executive summary | Done | Notebook section 0 |
| **Power BI dashboard** | Not covered here | |

---

## 13. Limitations and assumptions

We'd rather be upfront about these than have someone find them later:

- **No timestamps.** There's no true churn, recency or cohort analysis. "Retention" uses `Previous_Purchases` and the Habitual definition as proxies.
- **No cost data.** Margin impact is based on stated assumptions (discount depth *d* and a 50% gross margin). Swap in the real figures and the notebook recalculates everything.
- **Binary promo signal.** Both promo columns are identical, so promo dependency can't be measured on a scale.
- **Built-in confounds.** Promo use is fully tied to gender and subscription. Our promo-effect conclusions rely on the within-men comparison, which is the cleanest test the data allows, but it's still observational, not a controlled experiment. That's exactly why the sunset plan starts with a randomised holdout.
- **The data looks synthetic.** The numeric variables don't relate to one another, so clustering or ML would only find noise. We used simple, traceable rules on purpose.
- **Estimated annual value is a proxy.** It multiplies one observed ticket by the stated purchase frequency. It's directionally right but not a measured lifetime value.

---

## 14. How to reproduce

**Requirements:** Python 3.10+, and the packages `pandas`, `numpy`, `scipy`, `matplotlib` and `jupyter`.

```bash
pip install pandas numpy scipy matplotlib jupyter
jupyter notebook customer_value_analysis.ipynb
```

Then choose **Run All**. The notebook:

- reads `Dataset.csv` from the same folder,
- builds an in-memory SQLite database (no setup needed),
- writes the cleaned, feature-engineered data to `outputs/cleaned_customer_features.csv`.

Every number in this document is produced by that run.

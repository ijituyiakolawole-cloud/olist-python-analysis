# Do Late Deliveries Hurt Reviews? A Python Analysis of Olist Orders

**Headline: orders delivered just 1 to 3 days late average 3.29 stars, a full point below on-time orders (4.29), and the score bottoms out at about 1.7 once an order is more than a week late.**

A Python (pandas) analysis of about 96,000 delivered orders from a real Brazilian online marketplace, measuring how delivery delays relate to customer review scores. It continues my [SQL project](https://github.com/ijituyiakolawole-cloud/olist-sql-analysis) on the same data.

## Question

In my SQL project, late orders averaged a review score of 2.57 against 4.29 for on-time orders. This project asks the next question: **how does the review score change as an order gets later?**

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle, CC BY-NC-SA 4.0). I used two of its files: `olist_orders_dataset.csv` and `olist_order_reviews_dataset.csv`. The raw data is not included here because of its size and licence.

## Method

1. Loaded both files with `pd.read_csv` (99,441 orders and 99,224 reviews).
2. Converted the date columns from text to real dates with `pd.to_datetime`.
3. Kept delivered orders that have a delivery date (96,470 orders).
4. Calculated `days_late` as the actual delivery date minus the promised date, in whole days. A negative number means the order arrived early.
5. Joined each order to its review score with `.merge()`.
6. Grouped orders into lateness buckets with `pd.cut`, then counted orders and averaged review scores with `groupby` and `agg`.
7. Plotted the result with matplotlib.

## Results

| Delivery | Orders | Average review score |
|---|---|---|
| On time or early | 89,944 | 4.29 |
| 1 to 3 days late | 1,856 | 3.29 |
| 4 to 7 days late | 1,756 | 2.10 |
| 8 to 14 days late | 1,452 | 1.68 |
| 15+ days late | 1,345 | 1.72 |

![Average review score by delivery lateness](delivery_vs_reviews.png)

**What stands out**

- **The typical order arrives early.** The median order arrived 12 days before the promised date, so Olist's delivery estimates are very cautious and late delivery is rare.
- **The first few days late cost the most.** Moving from on time to just 1 to 3 days late drops the average score by a full point.
- **The damage levels out after about a week.** Orders 8 to 14 days late and 15+ days late score about the same (1.68 and 1.72), so the difference between them is small.

## Why this differs slightly from my SQL result

My SQL query counted 7,700 late orders, and this analysis counts 6,409 orders 1 or more days late. SQL compared exact timestamps, so an order delivered a few hours after the promised date started counted as late. Python measures whole days, so those orders count as 0 days late and sit in the on-time group. Both definitions are reasonable, and the conclusion is the same.

## Limits

- This shows an **association**, not proof of cause. Late orders may differ from on-time orders in other ways, such as product type or seller.
- Review scores are self-reported, and only customers who left a review are included.
- Data covers 2016 to 2018 and one marketplace in Brazil.

## Skills used

pandas (`read_csv`, `to_datetime`, filtering, `merge`, `cut`, `groupby` and `agg`), matplotlib charts, date arithmetic, and checking my results against an earlier SQL analysis.

## Files

- `olist_delivery_vs_reviews.ipynb`: the notebook, run top to bottom
- `delivery_vs_reviews.png`: the chart

## About me

**Akolawole Ijituyi**, aspiring data analyst, Computer Science student at Oduduwa University, Ipetumodu.
Portfolio: https://ijituyiakolawole-cloud.github.io
LinkedIn: https://www.linkedin.com/in/akolawole-ijituyi-571158321

# Bright Coffee Shop Sales Analysis

**An end-to-end data analytics project: raw transaction data turned into a CEO report, using Miro, Databricks SQL, Excel, Looker Studio and PowerPoint.**

> BrightLearn Data Analytics, Case Study 1
> Prepared by **Katleho Adelaide Matsuba** | Junior Data Analyst | November 2026
> [LinkedIn link] | [Email]

---

## TL;DR

A coffee shop business has a new CEO who wants to **grow revenue and improve product performance**. I analysed **149,116 transactions** (January to June 2023, three stores) to find out what sells, when it sells, and what to do about it.

| Finding | Result |
|---|---|
| Total revenue | **R698,812** from **214,470 units** (average sale about **R4.69**) |
| Top categories | **Coffee** (38.6%) and **Tea** (28.1%) earn **66.7%** of revenue |
| Top product type | **Barista Espresso**, R91.4K (13.1% of revenue) |
| Peak time | **10:30** is the busiest half-hour (R45.0K). The eight half-hours from 07:00 to 10:59 earn **45.8%** of revenue |
| Slow period | After 11:00 a half-hour averages about R17.8K, and evenings earn only **9%** |
| Growth | Monthly revenue grew **104%**, from R81.7K (January) to R166.5K (June), because **transactions doubled** while the average sale stayed flat |
| Weakest products | Packaged Dark chocolate (R755), Earl Grey (R1,271) and Spicy Eye Opener Chai (R1,336) |

**Recommendations:** market in the slow afternoon and evening slots, keep the best sellers stocked before the morning rush, and bundle and promote the weakest products.

> The dataset does not state a currency. Figures are shown in rand (R); the numbers are unchanged from the source data.

---

## 1. The business problem

The shop records every sale, but nobody had turned that data into decisions. The CEO asked:

1. Which products generate the most revenue?
2. What time of day does the store perform best?
3. What are the sales trends across products and time intervals?
4. What should we do to improve sales performance?

## 2. Skills this project shows

| Skill | Where |
|---|---|
| Planning | Data flow and architecture diagram in Miro |
| Data cleaning | Fixing decimal commas (`3,1` to `3.1`), type conversion, 30-minute time buckets |
| SQL | `GROUP BY`, `CASE`, window functions, date and string functions, ranking with `ORDER BY ... LIMIT` |
| Data quality | Row counts, duplicate checks, totals reconciled between SQL and Excel |
| Excel | 18 pivot tables, charts and a dashboard sheet |
| Dashboarding | A Looker Studio dashboard styled to match the presentation |
| Storytelling | A 9-slide CEO report with a plain-English explanation for every chart |

## 3. The data

| Item | Detail |
|---|---|
| Source | BrightLearn case study dataset, *Bright Coffee Shop Sales* |
| Period | 1 January to 30 June 2023 |
| Size | 149,116 transactions (one row per sale) |
| Stores | 3: Astoria, Hell's Kitchen, Lower Manhattan |
| Products

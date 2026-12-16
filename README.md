# 🛍️ Customer Revenue Analysis in Tableau

**Tableau Public · Data visualisation**

An interactive Tableau dashboard that breaks down $233.65M of e-commerce revenue by state, region, month, age group, gender and product category, and tests whether bigger discounts lead to bigger orders.

🔗 **[Open the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/victor.adrian7326/viz/shared/TGRPK3P88)**

![Customer analysis dashboard](https://user-images.githubusercontent.com/75166160/232820222-ce5c6eb4-48c7-46ce-b6d5-dfce29dbedaf.png)

---

## Business questions

1. Which states and regions generate the most revenue?
2. How does revenue change month to month?
3. Which age groups spend the most?
4. How does category revenue differ between female and male customers?
5. Do larger discounts lead to larger order quantities?

## Key insights

Figures are read from the published dashboard (October 2020 – September 2021).

- **The South leads.** The South brings in 38.4% of revenue, ahead of the Midwest (26.9%), West (17.6%) and Northeast (17.1%).
- **December 2020 was the standout month** at about $57.7M, roughly a quarter of the year's revenue, likely holiday-driven. Other months mostly ranged from $4M to $37M, with a second peak in April 2021 ($36.7M).
- **Customers aged 30–40 spend the most** ($44.8M), but spending is broad: every band from 20 to 70 contributes $37M–$45M. Under-20s ($7.0M) and over-70s ($23.6M) contribute less.
- **Mobiles & Tablets dominate for both genders** (about $66M from female and $64M from male customers), followed by Appliances and Entertainment, with similar patterns for both.
- **Discounts do not drive volume.** The quantity-vs-discount scatter shows no clear relationship: most orders are small at every discount level.

## Recommendations

- **Plan for the holiday peak.** Stock, staffing and campaigns should be sized for December, which can match three or four normal months.
- **Rethink blanket discounts.** Since discounts do not raise order quantity, test targeted offers and track margin, not only volume.
- **Prioritise the South and Midwest** for regional marketing, which together bring in about two-thirds of revenue.
- **Lead with Mobiles & Tablets** in campaigns for all customer segments, and use Appliances and Entertainment as cross-sell categories.

## Dashboard design

| Visual | Chart type | Why |
|---|---|---|
| Revenue per state | Filled map | Shows geographic concentration at a glance |
| Revenue per month | Line | Shows trend and seasonality |
| Revenue share per region | Donut | Four-part share of total |
| Revenue per age | Column | Compares ordered age bands |
| Sales by gender | Back-to-back bars | Compares categories for female vs. male |
| Quantity vs. discount | Scatter | Tests for a relationship |

A **category filter** at the top updates every view.

## Data

E-commerce customer and order dataset with customer details (location, region, age, gender), order date, product category, quantity, discount and revenue. The source data contains personal identifiers (such as names and ID numbers), so it is not stored in this repository; only aggregated results appear in the dashboard.

## Next steps

- Add the underlying calculated fields and a data dictionary to this repository.
- Add a profit or margin view so the discount analysis covers profitability, not only volume.

---

**Victor Adrian**, Data Analyst · [GitHub](https://github.com/VicAdri)

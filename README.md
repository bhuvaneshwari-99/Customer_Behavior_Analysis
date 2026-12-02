# Customer Behaviour Analysis
 
**Problem:** Who are our customers, what drives their spend, and where should a retailer focus marketing, discounts and subscriptions?
**Method:** Python (cleaning, EDA), PostgreSQL (10 business queries), Power BI dashboard, Gamma presentation.
**Data:** 3,900 retail transactions, 18 columns.
**Headline result:** Subscribers spend the same per order as non-subscribers ($59.49 vs $59.87), so the subscription is not yet lifting order value.
 
[View the presentation](https://customer-shopping-behavi-qhi8rby.gamma.site/)
 
---
 
## Key findings
 
| # | Finding | Number |
|---|---------|--------|
| 1 | Subscription does not raise spend per order | $59.49 (subscribers) vs $59.87 (non-subscribers). Only 27% of customers subscribe |
| 2 | Discounts are used on a large share of orders | 43% of purchases used a discount |
| 3 | Clothing is the top category by revenue | About $104K |
| 4 | Male customers bring in more total revenue | About $157.9K vs $75.2K for female customers. [Add: average spend per customer by gender, to show whether this is volume or spend] |
 
<img width="1122" height="688" alt="Screenshot 2026-11-20 201405" src="https://github.com/user-attachments/assets/ba8579f9-4536-44e0-8020-fffc76f9f651" />

 
---
 
## Recommendations
 
1. **Review the subscription offer.** Subscribers pay no more per order, so test benefits that raise basket size (for example a free-shipping threshold) rather than only rewarding existing spend.
2. **Test discount depth.** With 43% of orders discounted, check whether discounted orders are larger or just cheaper, and run an A/B test on a smaller discount.
3. **Focus category campaigns on Clothing and Accessories,** the two largest categories by revenue and order count.
4. **Compare age groups by average spend, not only total revenue,** before targeting any group.
These are hypotheses from one dataset, not validated interventions.
 
## Workflow
 
| Stage | Tool | What was done |
|-------|------|---------------|
| Load and inspect | Python (Pandas) | Checked structure, data types and missing values (37 missing review ratings) |
| Clean and engineer | Python | Filled missing ratings with the category median, converted columns to snake_case, added `age_group` (quartiles) and `purchase_frequency_days`, dropped `promo_code_used` (identical to `discount_applied`) |
| Store | PostgreSQL (SQLAlchemy, psycopg2) | Wrote the cleaned data to a `customer` table |
| Analyse | SQL | 10 business questions: revenue by gender, discount behaviour, subscriber spend, shipping, segmentation, top products per category, revenue by age group |
| Report | Power BI | Interactive dashboard with slicers for subscription, gender, category and shipping type |
| Present | Gamma | Findings deck |
 
## Dashboard
 
KPIs: average purchase amount, average review rating, number of customers. Charts: customers by subscription status, revenue and orders by category, revenue by age group. Slicers: subscription status, gender, category, shipping type.
 
## Limitations
 
* The dataset has no order dates, so trends and seasonality over time cannot be studied.
* Revenue totals reflect how many customers are in each group, so compare averages before drawing conclusions.
* Missing review ratings were filled with the category median, which can hide real variation.
* The data looks like a sample or simulated dataset, so treat the results as a demonstration of method.
## Repository structure
 
```
Customer_Behaviour_Analysis/
├── README.md
├── requirements.txt
├── data/raw/customer_shopping_behavior.csv
├── notebooks/Data_Analysis.ipynb
├── sql/SQL_Queries.sql
├── powerbi/PowerBI_Dashboard.pbix
└── images/                 dashboard screenshots
```
 
## How to run
 
```bash
git clone https://github.com/bhuvaneshwari-99/Customer_Behaviour_Analysis.git
cd Customer_Behaviour_Analysis
pip install -r requirements.txt
export PG_PASSWORD=your_password   # for the PostgreSQL step
jupyter notebook notebooks/Data_Analysis.ipynb
```
 
Then run `sql/SQL_Queries.sql` against the `customer` table and open the `.pbix` file in Power BI Desktop.
 
## Author
 
**Bhuvaneshwari L** · [LinkedIn](https://www.linkedin.com/in/bhuvaneshwaril/) · [GitHub](https://github.com/bhuvaneshwari-99) · lbhuvaneshwari729@gmail.com

---
<p align="center"><i>If you found this project useful, please give it a ⭐</i></p>
 

# NovaGear: Customer Retention & Revenue Analytics

## Client Brief
**NovaGear** is a UK-based, non-store online wholesale and lifestyle/giftware retailer (~100 employees) serving both direct retail buyers and B2B wholesale accounts across multiple countries.

**Stakeholders:**
- **Head of Growth:** Focused on cutting customer churn, improving repeat purchases, and targeting high-impact retention campaigns.
- **Founder:** Needs fast, trustworthy answers on business performance without waiting in an analyst queue.

**Data Source:** Online Retail II dataset (UCI/Kaggle) — two years of transaction logs (Dec 2009 – Dec 2011).

## Five Business Questions
1. How is NovaGear's monthly revenue trending across our top countries, and how much revenue are we losing to order cancellations?
2. Who are NovaGear's regular and one-time customers, and which group drives the bulk of revenue?
3. Which products bring in regular customers, and how much revenue do they generate?
4. Which products or customer groups see the highest drop-off over time?
5. Who are NovaGear's high-risk, high-value customers, and how much revenue can NovaGear protect by retaining them?

## Repository Structure
- `data/raw/` — Untouched source dataset (ignored by Git)
- `data/clean/` — Reproducible cleaned outputs (ignored by Git)
- `notebooks/` — Exploratory Jupyter notebooks
- `src/` — Final Python cleaning and modeling scripts
- `sql/` — SQL queries and schema definitions
- `docs/` — Data dictionary, business memo, and AI log
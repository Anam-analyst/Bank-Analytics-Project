# Bank Analytics Project

**Anam Saifi** | BBA Graduate | Aspiring Business Analyst (SQL · Excel · Tableau · Power BI)

> Turning loan and credit/debit transaction data into business decisions: **24 KPIs in MySQL** and **6 dashboards across Excel, Tableau and Power BI**, built on 65,535 loans and 100,000 transactions.

---

## My Contribution

In this group project I worked end to end, from raw data to insights:

- **Cleaned and prepared the raw bank data in Power BI** (loan and transaction tables) so every figure in the project comes from checked data.
- **Wrote the MySQL queries for all 24 KPIs** (12 loan and 12 transaction KPIs), using `SUM`, `COUNT`, `CASE WHEN`, `GROUP BY`, `ROUND`, `NULLIF` and the `LAG()` window function.
- **Built dashboards in all three tools:** Excel, Tableau and Power BI, with slicers for bank, branch, state, grade, purpose and year.
- **Turned the numbers into insights and recommendations**, so each dashboard answers a business question.

**Tools:** Excel · MySQL · Tableau · Power BI

---

## What This Project Answers

1. How large is the loan book, and who borrows?
2. How well do borrowers repay, and where is the default risk?
3. Do credits and debits stay balanced across banks and branches?
4. Which transactions look risky or suspicious?

**Workflow:** Raw bank data → Cleaned in Power BI → KPIs in MySQL → 6 dashboards → Insights

---

## Headline Numbers

| Dashboard | Key finding |
|---|---|
| Excel: Loans | 52.36M funded across 2,000 loans; 10.3% of accounts (206) in default; 26–45 year-olds hold 64.9% of the amount |
| Excel: Transactions | 127.60M credit vs 127.29M debit across 100,000 transactions; credit-to-debit ratio 1.0025 |
| Tableau: Loans | 869.6M funded across 65,535 loans; 965.4M collected; default rate 2.06% vs delinquent rate 13.16% |
| Tableau: Transactions | 254.89M moved; credit, debit and bank transfer each about 33%; 10,428 high-risk transactions flagged |
| Power BI: Loans | Grade B holds 84.06% of the amount; Services and Trade take 88% of lending; Sangrur is the top city at 8.2M |
| Power BI: Transactions | Credit 21M vs debit 20.88M; spend spread evenly across branches (3.3M–3.6M) |

---

## KPI Framework (24 measures)

**Loan KPIs (12):** Total Funded Amount, Total Loans, Total Collection, Total Interest, Total Fees, Principal Received, Total Late Fees, Total Recoveries, Default Loan Count, Delinquent Loan Count, Default Loan Rate, Delinquent Loan Rate

**Transaction KPIs (12):** Total Credit Amount, Total Debit Amount, Credit-to-Debit Ratio, Net Transaction Amount, Account Activity Ratio, Transactions per Day/Week/Month, Amount by Branch, Volume by Bank, Method Distribution, Branch Monthly Growth, High-Risk Flag (amount of 4,000 or more), Suspicious Frequency

### SQL techniques used

- `SUM()` and `COUNT()` with `WHERE` for money KPIs and default/delinquent counts
- `CASE WHEN` to turn each loan into 1 or 0 and calculate rates
- `GROUP BY` for totals by branch, bank and payment method
- `NULLIF` to avoid division by zero in ratios
- `LAG()` window function for month-on-month branch growth

---

## Key Insights

1. **Healthy, self-funding loan book:** collections exceed the amount lent (965.4M on 869.6M funded in Tableau).
2. **Lending is concentrated:** Services and Trade take 88% of the amount, and Grade B holds 84%.
3. **Prime-age, short-term borrowers:** 26–45 year-olds hold 65% of the amount, and 95% is on 36-month terms.
4. **Delinquency is the early warning:** 13.16% of loans are delinquent against 2.06% in default.
5. **Cash flow is balanced:** credit 127.60M vs debit 127.29M, with banks, branches and methods all within about 3%.
6. **Risk flags repeat every month:** 10,428 transactions of 4,000+ were flagged.

## Recommendations

1. **Track delinquent loans early:** 8,624 loans are late but not yet in default, the best place to act.
2. **Spread lending wider:** reduce dependence on Services, Trade and Grade B.
3. **Review the high-risk rule:** a flat 4,000 limit gives 10,428 alerts; adding customer history would separate fraud from large normal payments.
4. **Fix data gaps before reporting:** some loans have no branch recorded, and December and Q4 are partial periods.

---

## Connect

**Anam Saifi**
LinkedIn: [linkedin.com/in/anam-indianb74014246](https://www.linkedin.com/in/anam-indianb74014246) · Email: anamsaifi4993@gmail.com

---

## Project Team (Group of 6)

This was a group project. Team members:

1. Anam Saifi
2. Rahul
3. Darshu
4. Gyanu
5. Gulam Khalid
6. Prakarsha

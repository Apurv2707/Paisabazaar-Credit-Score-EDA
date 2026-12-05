# PaisaBazaar Credit Score Analysis (EDA)

What customer behaviors separate Good, Standard and Poor credit scores? An exploratory analysis of 100,000 customer records from a digital credit marketplace.

## Problem
Paisabazaar helps customers find loans and credit cards, so understanding creditworthiness matters for approvals and risk management. This project looks at which financial habits and profile features are linked to credit score.

## Dataset
- 100,000 rows × 28 columns, 8 months of records per customer. Source: [add dataset link]
- Features include income, monthly balance, credit utilization, payment delays, credit mix and credit score.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn

## What I Did
1. **Cleaned the data:** removed duplicates, trimmed whitespace in text columns, fixed SSN formatting, converted data types, and standardized messy categories in `Payment_of_Min_Amount` and `Payment_Behaviour`.
2. **Explored 7 relationships** with count plots, box plots, a scatter plot and histograms.

## Key Insights
- **Missed minimum payments** are more common among Poor and Standard credit scores; Good scores mostly pay on time.
- **More delayed payments** and longer delays go with Poor credit scores.
- **Higher and more stable income** goes with Good scores, and a Good or Standard credit mix is common among Good scores.
- **Customers who pay minimums on time keep higher monthly balances.**
- Most customers use **25–40%** of their available credit, and most hold **4–8 bank accounts** (5–6 is most common).

## Limitations
- This is exploratory analysis. It shows association, not cause.

## Project Structure
```
notebooks/paisabazaar_credit_score_eda.ipynb
requirements.txt
```
The raw dataset contains personal-style fields (name, SSN), so it is not included here. Download it from the source link above.

## How to Run
```
pip install -r requirements.txt
jupyter notebook notebooks/paisabazaar_credit_score_eda.ipynb
```


# Zippto Night Owl Analytics

**Business analytics and unit economics of late-night grocery delivery.**

Zippto launched midnight-to-4 AM grocery delivery across four cities. This project evaluates whether the service creates sustainable economics or whether late-night demand is being subsidised at a loss.

## Project status

Early-stage project setup. Findings and metrics will be published only after the data-quality pipeline and calculations have been implemented and validated.

## Business objectives

- Assess late-night demand and customer repeat behaviour.
- Measure revenue and contribution margin by city and hour band.
- Evaluate delivery reliability for night versus day orders.
- Analyse the free-delivery experiment using customer-level assignment.
- Translate the evidence into a clear operating recommendation.

## Dataset

The challenge dataset contains approximately 300,000 order records across 16 weeks, alongside customer, store, rider, experiment-assignment and operating-cost data.

The raw dataset is intentionally excluded from this repository. Refer to the official challenge download and submission instructions for access. No private data, credentials or local environment files should be committed.

## Planned analytical workflow

1. **Data audit and cleaning** — inspect duplicates, city labels, UTC/IST timestamp handling, refunds and test orders; record row counts before and after each treatment.
2. **Analytical model** — load validated data into PostgreSQL and document table relationships and metric definitions.
3. **Business analysis** — answer the 12 challenge questions with reproducible SQL.
4. **Unit economics** — build the contribution-margin calculation from the supplied cost assumptions, including night-store costs on nights with no orders.
5. **Experiment analysis** — assess assignment balance and estimate treatment effects on customer-level conversion, order frequency, AOV and margin, with uncertainty intervals and week-by-week checks.
6. **Reporting and deployment** — publish an interactive dashboard and a concise CFO decision memo.

## Repository structure

```text
data/        Dataset instructions; raw data stays local
notebooks/   Exploratory analysis and documented investigations
src/         Reusable Python cleaning and analysis code
sql/         Reproducible SQL queries and views
dashboard/   Interactive dashboard application
reports/     Final report and CFO memo
tests/       Data and metric validation tests
docs/        Data dictionary, decisions and methodology
```

Folders will be added as the work is implemented.

## Tools

Python, Pandas, SQL, PostgreSQL, statistical analysis and Streamlit. Final tooling choices may be refined as the requirements are implemented.

## Deliverables

- Public GitHub repository with reproducible analysis.
- Live dashboard.
- Public report containing the findings, methodology and business recommendation.

## AI use and verification

AI tools may assist with coding, debugging and analysis planning. Analytical definitions, generated code and reported results will be checked against source data, independent calculations and validation tests. The final report will document where AI helped and where its output required correction.

## Disclaimer

This is an independent analytical project created for a hiring challenge. Zippto is the fictional business described in the supplied problem statement; this repository is not affiliated with a real company.

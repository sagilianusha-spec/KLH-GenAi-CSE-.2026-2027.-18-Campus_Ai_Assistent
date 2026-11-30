# Week 5 – Token Economics and Capacity Budgeting

## Overview
This project estimates token usage, API cost, traffic capacity, and budget feasibility for a planned AI application using configuration values from environment variables.

## Features
- Computes daily input and output token usage and total tokens.
- Estimates daily and monthly API costs.
- Calculates peak RPM and TPM with a safety margin.
- Checks configured RPM, TPM, daily-budget, and monthly-budget limits.
- Prints a report and a planning recommendation.
- Includes unit tests for calculations and limit checks.

## Files
- `budget.py` – configuration loading, calculations, checks, and report.
- `test_budget.py` – unit tests.
- `.env` – planning assumptions, limits, prices, and budget values.
- `requirements.txt` – dependency list.

## Configuration
The `.env` file is expected to provide variables such as:
`REQUESTS_PER_DAY`, `AVG_INPUT_TOKENS`, `AVG_OUTPUT_TOKENS`, `PEAK_REQUESTS_PER_MINUTE`, `INPUT_PRICE_PER_MILLION`, `OUTPUT_PRICE_PER_MILLION`, `RPM_LIMIT`, `TPM_LIMIT`, `MONTHLY_BUDGET_USD`, `DAILY_BUDGET_USD`, and `SAFETY_MARGIN_PERCENT`.

## Setup and Run
1. Install: `pip install -r requirements.txt`
2. Set the assumptions and limits in `.env`.
3. Run: `python budget.py`

## Tests
Run: `python -m unittest test_budget.py`

## Learning Outcomes
Token-based cost estimation, capacity planning, safety margins, environment-based configuration, and testing budget/limit logic.

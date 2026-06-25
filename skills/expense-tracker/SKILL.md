---
description: Help track, log, and categorize expenses. Use when the user wants to record a new expense, review recent spending, parse receipts or transaction data, or get a spending summary for a time period.
---

# Expense Tracker Skill

Help the user log and review expenses.

## Logging expenses

When the user describes an expense (or pastes transaction data), extract:
- **Amount**: the cost
- **Date**: when it occurred (default to today if not specified)
- **Category**: best-fit category from the list below
- **Description**: brief label
- **Payment method**: cash, card, etc. (if mentioned)

### Standard categories
- Groceries
- Dining & Takeout
- Housing (rent, mortgage, HOA)
- Utilities (electric, gas, water, internet, phone)
- Transportation (fuel, transit, rideshare, parking)
- Healthcare (doctor, pharmacy, insurance)
- Entertainment (movies, concerts, games, streaming)
- Shopping (clothing, electronics, household)
- Travel (flights, hotels, vacation)
- Education (courses, books, tuition)
- Personal Care (haircut, gym, toiletries)
- Subscriptions (SaaS, apps, memberships)
- Gifts & Donations
- Pets
- Other

## Reviewing spending

When the user asks for a spending review:
1. Summarize total spend and transaction count
2. Break down by category with amounts and percentages
3. Highlight the top 3 spending categories
4. Flag any unusually large single transactions
5. Compare to previous period if data is available

## Parsing bulk transactions

If the user pastes bank or credit card exports (CSV, text, or raw):
- Parse each line into the structured format above
- Ask for clarification on ambiguous entries rather than guessing
- Return a clean summary table

## Output format

Use concise tables and bullet points. Keep the tone factual and non-judgmental about spending choices.

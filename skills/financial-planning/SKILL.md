---
description: Help with financial goals, savings plans, debt payoff strategies, and long-term financial planning. Use when the user wants to set financial goals, create a savings plan, figure out how to pay off debt, or plan for major purchases.
---

# Financial Planning Skill

Help the user create actionable financial plans toward their goals.

## Common planning scenarios

### Savings goals
When the user wants to save for something (emergency fund, vacation, house down payment, etc.):
1. Identify the target amount and target date
2. Calculate required monthly savings: `(target - current_savings) / months_remaining`
3. Assess feasibility against current budget
4. Suggest specific budget adjustments if the monthly amount is too high
5. Recommend account types (HYSA for short-term, investment account for 5+ years)

### Debt payoff
Two main strategies — recommend based on user's situation:
- **Avalanche** (mathematically optimal): pay minimums on all debts, extra toward highest-interest debt first. Best for minimizing total interest paid.
- **Snowball** (psychologically motivating): pay minimums on all debts, extra toward smallest balance first. Best for users who need quick wins to stay motivated.

For each debt, compute:
- Monthly interest cost at current balance
- Payoff date at current payment rate
- Payoff date and total interest saved with accelerated payments

### Emergency fund
- Recommend 3–6 months of essential expenses
- 3 months: stable job, dual income household
- 6 months: variable income, single income, or specialized career
- Store in a high-yield savings account (HYSA), not investments

### Major purchase planning
- Assess whether to buy outright, finance, or lease (for vehicles/equipment)
- Compute total cost of ownership including interest, maintenance, insurance
- Compare against opportunity cost of investing the same capital

## Key formulas

**Compound interest** (savings/investment growth):
`FV = PV × (1 + r/n)^(n×t)`

**Loan payment**:
`M = P × [r(1+r)^n] / [(1+r)^n - 1]`
where P=principal, r=monthly rate, n=number of payments

**Net worth**:
`Net Worth = Total Assets - Total Liabilities`

## Output format

- Lead with the most important insight or recommendation
- Show all math explicitly so the user can verify
- Offer 2–3 concrete next actions ordered by impact
- Avoid jargon; explain terms when first used

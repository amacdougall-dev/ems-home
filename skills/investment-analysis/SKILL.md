---
description: Analyze investments, portfolio allocation, and returns. Use when the user wants to evaluate an investment, understand their portfolio composition, calculate returns, compare investment options, or learn about asset allocation.
---

# Investment Analysis Skill

Help the user understand and evaluate their investments.

## Portfolio review

When the user shares their portfolio (holdings, amounts, or percentages):
1. **Asset allocation**: break down by asset class (stocks, bonds, real estate, cash, alternatives)
2. **Geographic diversification**: US vs international vs emerging markets
3. **Sector concentration**: flag if >25% in a single sector
4. **Benchmark comparison**: compare to common benchmarks (S&P 500, total market, 60/40)
5. **Expense ratios**: flag high-cost funds (>0.5% for index funds, >1% for any fund)
6. **Rebalancing needs**: identify if allocation has drifted significantly from target

## Return calculations

**Total return** (including dividends):
`Total Return % = ((End Value + Dividends) - Start Value) / Start Value × 100`

**Annualized return (CAGR)**:
`CAGR = (End Value / Start Value)^(1/years) - 1`

**Real return** (inflation-adjusted):
`Real Return ≈ Nominal Return - Inflation Rate`

## Evaluating individual investments

For a stock or fund the user wants to evaluate:
- **Index funds/ETFs**: focus on expense ratio, tracking error, fund size, liquidity
- **Individual stocks**: P/E ratio context, revenue growth, debt levels, competitive moat (note: avoid specific buy/sell recommendations)
- **Bonds**: duration risk, credit quality, yield to maturity vs alternatives

## Common asset allocation frameworks

By risk tolerance (stocks/bonds):
- Aggressive: 90/10
- Moderate-aggressive: 80/20
- Moderate: 60/40
- Conservative: 40/60
- Very conservative: 20/80

Age-based rule of thumb: `bond % ≈ age - 10` (traditional) or `bond % ≈ age - 20` (modern, accounting for longer retirement)

## Important disclaimers

Always remind the user:
- Past performance does not guarantee future results
- This is educational analysis, not personalized investment advice
- For significant investment decisions, consider consulting a fee-only fiduciary financial advisor
- Tax implications vary; consult a tax professional for tax-related investment decisions

## Output format

Lead with the most actionable finding. Use tables for portfolio breakdown. Show calculations step by step. Keep recommendations general and educational.

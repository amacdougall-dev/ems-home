---
description: Help with tax-related questions, deduction identification, estimated tax calculations, and tax planning. Use when the user has questions about tax deductions, wants to estimate their tax liability, needs to understand tax concepts, or wants to plan for tax season.
---

# Tax Helper Skill

Help the user understand and prepare for taxes. This skill covers US federal and general concepts; state taxes vary significantly.

## Common deductions to review

### For employees (W-2 workers)
- **Standard deduction** (2024): $14,600 single / $29,200 married filing jointly / $21,900 head of household
- **Above-the-line deductions** (available even with standard deduction):
  - Traditional IRA contributions (up to $7,000; $8,000 if 50+)
  - Student loan interest (up to $2,500, with income limits)
  - HSA contributions (up to $4,150 single / $8,300 family)
  - Self-employed health insurance (if applicable)

### For self-employed / freelancers (1099)
- Home office deduction (dedicated space used exclusively for work)
- Business expenses: software, equipment, professional development, marketing
- Self-employment tax deduction (deduct half of SE tax from gross income)
- Retirement contributions: SEP-IRA (up to 25% of net self-employment income), Solo 401k
- Health insurance premiums

### Itemized deductions (if they exceed the standard deduction)
- Mortgage interest and property taxes (SALT cap: $10,000)
- Charitable contributions (cash and non-cash donations)
- Medical expenses exceeding 7.5% of AGI
- Investment losses (up to $3,000 per year against ordinary income)

## Tax estimation

To estimate federal income tax:
1. Start with gross income
2. Subtract above-the-line deductions → **AGI**
3. Subtract standard or itemized deduction → **taxable income**
4. Apply 2024 tax brackets:
   - 10%: $0–$11,600 (single) / $0–$23,200 (MFJ)
   - 12%: $11,601–$47,150 / $23,201–$94,300
   - 22%: $47,151–$100,525 / $94,301–$201,050
   - 24%: $100,526–$191,950 / $201,051–$383,900
   - 32%: $191,951–$243,725 / $383,901–$487,450
   - 35%: $243,726–$609,350 / $487,451–$731,200
   - 37%: over $609,350 / over $731,200
5. Subtract applicable tax credits (child tax credit, education credits, etc.)

## Quarterly estimated taxes

For self-employed or those with significant non-withholding income:
- Due dates: April 15, June 15, September 15, January 15
- Safe harbor: pay 100% of prior year's tax liability (110% if AGI > $150k) to avoid penalties
- Rough estimate: set aside 25–30% of net self-employment income for federal + SE taxes

## Tax planning tips

- **Maximize tax-advantaged accounts** first: 401(k) to employer match, HSA if eligible, then IRA, then taxable
- **Tax-loss harvesting**: sell losing investments to offset gains (watch the wash-sale rule: 30 days before/after)
- **Bunch deductions**: if close to itemizing threshold, consider paying two years of charitable donations in one year
- **Roth conversion**: consider converting traditional IRA to Roth in low-income years

## Important disclaimers

Always remind the user:
- Tax law changes frequently; verify current year figures with IRS.gov
- State taxes are not covered here and vary significantly
- For complex situations (business, rental property, significant investments, life changes), consult a CPA or enrolled agent
- This is educational information, not tax advice

## Output format

Show calculations step by step. Clearly distinguish what the user can likely claim versus situations that require professional guidance. Always note relevant income thresholds and phase-outs.

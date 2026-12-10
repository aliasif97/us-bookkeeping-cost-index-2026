# US Bookkeeping and Accounting Cost Index 2026

Wage and compensation benchmarks from BLS (OEWS and ECEC) and Robert Half's 2027 Salary Guide, published prices from seven US outsourced bookkeeping and accounting providers, and Finbryn's own published US rate card. Every figure was re-checked against the publisher's own live page on 2026-10-21 (version 2026.2; first compiled 2026-09-29).

**Disclosure:** Finbryn sells outsourced bookkeeping services in the US and competes with the providers listed here. Its own prices are the rows in the `finbryn-us-tiers` category. This dataset records published prices. It does not rank providers or claim that any provider is better or cheaper.

- Canonical page: https://finbryn.com/us/guides/us-bookkeeping-cost-index-2026
- Latest CSV: https://finbryn.com/data/us-bookkeeping-cost-index-2026.csv
- Version: 2026.2 (2026-10-21). See `CHANGELOG.md`.
- Licence: CC BY 4.0

## What this measures

This dataset compares three things for US small-business bookkeeping and accounting in 2026:

1. **In-house wage benchmarks** from the US Bureau of Labor Statistics (BLS) Occupational Employment and Wage Statistics (OEWS) program and the BLS Employer Costs for Employee Compensation (ECEC) release, plus Robert Half's 2027 Finance and Accounting Salary Guide (national figures by role and, for Senior Accountant, three metro pages).
2. **A derived "fully loaded" in-house cost estimate**, calculated as Robert Half's base salary midpoint multiplied by 1.30, to allow for payroll taxes and benefits on top of wages. The 1.30 multiplier is Finbryn's planning assumption. It is not a published BLS or Robert Half figure. For context, the ECEC rows in this file put total compensation at 1.46 times wages and salaries for all civilian workers (49.46 / 33.85). ECEC counts paid leave as a benefit while an annual salary already includes it, so the two ratios are not directly comparable. Readers can apply their own multiplier to the `salary midpoint` rows.
3. **Published prices** from seven US outsourced bookkeeping and accounting providers, plus Finbryn's own published rate card, all read on the same day.

Every row states its category, the item measured, the metric and unit, the source URL, the date that source was checked, and a note where context applies (for example, whether a price is billed annually, or what a plan covers).

## Method

Each figure was read from the publisher's own live page (bls.gov, roberthalf.com, or a provider's own public pricing page) on the date in the row's `source_date` column. No figure is copied from a review site, aggregator or search snippet. Where a figure is derived rather than published (the fully loaded rows), the `note` column states the calculation.

The dataset excludes state-level wage medians that have not been checked against the BLS primary data files. It has no rows for any country other than the United States. Every figure is a US national benchmark, a named US metro for one role (Chicago IL, New York NY, San Francisco CA), or a named provider's published US price.

## Limitations

- **Plans are not like for like.** Providers differ on expense caps, cash or accrual basis, whether tax filing, payroll or a dedicated bookkeeper is included, and how they bill. Read the `note` column before comparing two rows. This is a record of published prices, not a ranking.
- **"Starting at" and "from" prices** are recorded as the provider states them. Where a page says "starting at", the metric says so.
- **Billing basis varies.** Where a page shows both annual and monthly billing, the `metric` column says which one the value is, and the `note` column gives the other where the page shows it.
- **Providers were chosen by Finbryn from those that publish US prices.** Providers that quote only after a call are not included, and some providers that do publish prices are also not included. The list is not exhaustive and is not a random sample.
- **Finbryn's own rate card is included and labelled.** Finbryn publishes this dataset and sells the services priced in the `finbryn-us-tiers` rows. Those rows come from the same published rate card that appears on finbryn.com/us/pricing.
- **Robert Half Low, Mid and High.** The role pages show Low, Mid and High base salary values. The pages' structured data labels them the 25th percentile, median and 75th percentile, so `salary range low` and `salary range high` are not the minimum and maximum pay for the role. The visible page describes Low, Mid and High as experience levels (new to the role, moderate experience, and so on).
- **Prices change.** Treat each row as accurate on its `source_date` only, and confirm on the source page before relying on a figure.
- **Bench.** The Bench rows are the prices shown on bench.co. Bench's own transition FAQs (https://www.bench.co/transition-faqs) state that services continue under Employer.com's ownership.

## Coverage

- Temporal coverage: 2025-05/2026-10 (May 2025 OEWS reference month to the 2026-10-21 check date)
- Geographic coverage: United States (national benchmarks, plus three named US metros for one role: Chicago IL, New York NY, San Francisco CA)

## Variables measured

- BLS OEWS median annual wage by occupation
- BLS ECEC hourly compensation cost (wages and benefits)
- Robert Half 2027 Salary Guide midpoint by role
- Robert Half Senior Accountant salary range and midpoint by metro
- Fully loaded in-house cost estimate (1.30x base salary)
- Published price by outsourced bookkeeping or accounting provider (monthly, or per project where the unit says so)
- Finbryn published US rate card price by tier

## Files

- `us-bookkeeping-cost-index-2026.csv`: one row per measured item, UTF-8, comma separated. Columns:

| Column | Meaning |
| --- | --- |
| `category` | Group: `bls-national`, `bls-ecec`, `roberthalf-national`, `roberthalf-metro`, `loaded-cost-estimate`, `provider-pricing`, `finbryn-us-tiers`. |
| `item` | The occupation, role or provider plan measured. |
| `metric` | What the value is, for example median annual wage, salary midpoint, monthly price, starting monthly price. |
| `value_usd` | The value in US dollars. |
| `unit` | `usd/year`, `usd/hour`, `usd/month` or `usd/project`. |
| `source_url` | The publisher's page the value was read from. |
| `source_date` | The date the page was checked, `YYYY-MM-DD`. |
| `note` | Context: plan scope, billing basis, or the calculation for a derived row. |

- `LICENSE`: the CC BY 4.0 legal code.
- `CHANGELOG.md`: what changed in each version.
- `CITATION.cff`: machine-readable citation.

## Sources (checked 2026-10-21)

- [BLS Occupational Outlook Handbook: Bookkeeping, Accounting, and Auditing Clerks](https://www.bls.gov/ooh/office-and-administrative-support/bookkeeping-accounting-and-auditing-clerks.htm)
- [BLS Occupational Outlook Handbook: Accountants and Auditors](https://www.bls.gov/ooh/business-and-financial/accountants-and-auditors.htm)
- [BLS Occupational Outlook Handbook: Financial Managers](https://www.bls.gov/ooh/management/financial-managers.htm)
- [BLS Employer Costs for Employee Compensation, June 2026 release](https://www.bls.gov/news.release/ecec.nr0.htm)
- Robert Half 2027 Salary Guide role pages: [Full Charge Bookkeeper](https://www.roberthalf.com/us/en/job-details/full-charge-bookkeeper), [Staff Accountant](https://www.roberthalf.com/us/en/job-details/staff-accountant), [Senior Accountant](https://www.roberthalf.com/us/en/job-details/senior-accountant), [Accounting Manager](https://www.roberthalf.com/us/en/job-details/accounting-manager), [Corporate Controller](https://www.roberthalf.com/us/en/job-details/corporate-controller), [Chief Financial Officer](https://www.roberthalf.com/us/en/job-details/chief-financial-officer)
- Robert Half Senior Accountant metro pages: [Chicago IL](https://www.roberthalf.com/us/en/job-details/senior-accountant/chicago-il), [New York NY](https://www.roberthalf.com/us/en/job-details/senior-accountant/new-york-ny), [San Francisco CA](https://www.roberthalf.com/us/en/job-details/senior-accountant/san-francisco-ca)
- Provider pricing pages: [Bench](https://bench.co/pricing), [Pilot](https://pilot.com/pricing), [Bookkeeper360](https://bookkeeper360.com/pricing/), [1-800Accountant](https://1800accountant.com/pricing), [Xendoo](https://xendoo.com/xendoo-pricing/), [Zeni](https://www.zeni.ai/pricing), [inDinero](https://www.indinero.com/pricing/)
- [Bench transition FAQs](https://www.bench.co/transition-faqs)
- [Finbryn US pricing](https://finbryn.com/us/pricing)

## Licence

This dataset is published under **CC BY 4.0** (Creative Commons Attribution 4.0 International, https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose, including commercially, as long as you give appropriate credit and say if you changed it. Suggested credit: "Finbryn, US Bookkeeping and Accounting Cost Index 2026 (version 2026.2), https://finbryn.com/us/guides/us-bookkeeping-cost-index-2026, licensed under CC BY 4.0". The legal code is in `LICENSE`.

The licence covers Finbryn's selection, arrangement, derived rows and notes. It grants no rights in anyone else's material: BLS figures are US government works in the public domain, and the Robert Half and provider figures are facts reported from their publishers' pages, which remain subject to those publishers' own terms.

## How to cite

Finbryn. (2026). *US Bookkeeping and Accounting Cost Index 2026* (Version 2026.2) [Data set]. https://finbryn.com/us/guides/us-bookkeeping-cost-index-2026

A machine-readable citation is in `CITATION.cff`.

## Corrections

If a row no longer matches the publisher's page, open an issue in this repository or write to hello@finbryn.com with the row and the source page. Corrections are logged in `CHANGELOG.md`.

## Publisher

Published by Finbryn, https://finbryn.com

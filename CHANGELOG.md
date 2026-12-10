# Changelog

All dates are the day the change was made. Each version re-reads the cited publisher pages.

## 2026.2 (2026-10-21)

Every row re-checked against the publisher's own live page on 2026-10-21. `source_date` is now 2026-10-21 on every row.

Changed:
- Bookkeeper360: the earlier Monthly and Weekly plan rows are removed; the page now shows "From $400 / month" (monthly and weekly books). Added `Bookkeeper360, Bookkeeping` at 400 as a starting price.
- Bookkeeper360: the "onboarding project" row is renamed `Setup & Prior Bookkeeping` (starting price 1000), which is how the page now labels it. The page does not call it an onboarding fee.
- Zeni and inDinero: metric now reads "starting monthly price" to match the "Starting at" wording on their pages.
- Robert Half: `source_url` for Staff Accountant, Accounting Manager, Corporate Controller and Chief Financial Officer now points to each role's page. It previously pointed to the guide hub page, which shows no dollar figures.
- Bench: `source_url` now https://bench.co/pricing (it was https://www.bench.co/). Notes now give the 12-month plan prices shown on the page.
- 1-800Accountant: notes now state what each plan lists (Tax Advisory lists no tax filing or bookkeeping; Business Complete adds bookkeeping).
- Derived "fully loaded" rows: `source_url` now points to the Robert Half page for the base midpoint; the note states the 1.30 multiplier is a disclosed estimate.
- The BLS benefits-share note (31.6%) is marked as derived (15.61 / 49.46).
- Finbryn rows: `source_url` is https://finbryn.com/us/pricing; the white-label row is renamed `White-Label FTE for accounting firms`.
- Temporal coverage is now 2025-05/2026-10.
- Added three rows: the Senior Accountant salary midpoint for Chicago IL (120938), New York NY (132064) and San Francisco CA (131580), the middle values Robert Half shows on each metro page.

Unchanged values: all BLS, ECEC and Robert Half figures, and the Bench, Pilot, 1-800Accountant, Xendoo, Zeni, inDinero and Finbryn prices.

Added: `CHANGELOG.md`, `LICENSE` (CC BY 4.0 legal code), a conflict-of-interest disclosure at the top of `README.md`, a Limitations section and a column dictionary. Notes on the Robert Half rows now say the page's structured data labels Low, Mid and High as the 25th percentile, median and 75th percentile. Notes on the Bench, Pilot, 1-800Accountant, Zeni and Finbryn white-label rows give fuller plan scope and billing terms.

## 2026.1 (2026-09-29)

First release. Wage figures checked 2026-09-29 (BLS) and 2026-10-01 (Robert Half); provider prices checked 2026-09-29 and 2026-10-01. Licence CC BY 4.0.

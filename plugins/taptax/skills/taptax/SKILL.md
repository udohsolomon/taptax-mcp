---
name: taptax
description: 'UK self-employed tax with TapTax: tax owed so far, receipts and expenses, mileage, invoices, the transaction review queue, PAYE tax codes, tax reliefs and allowances people may be missing, and Making Tax Digital quarterly updates and deadlines for sole traders and landlords.'
---

# TapTax

TapTax is Making Tax Digital (MTD) software for UK sole traders and landlords.
It keeps their income, expenses, mileage and invoices, estimates their tax, and files their quarterly updates to HMRC.
Use these tools when someone asks about their own UK self-employed or property tax, their TapTax records, MTD, or which UK tax reliefs they could claim.

## Facts to work with

- Money is in pounds sterling. Amounts are VAT-inclusive unless a tool says otherwise.
- UK tax years run 6 April to 5 April and are written like `2026-27`.
- MTD quarterly updates are cumulative: each one covers 6 April to the end of the quarter (5 July, 5 October, 5 January, 5 April) and is due on the 7th of the month after.
- Estimates are not tax advice. Say so when someone is about to rely on a figure.

## Signing in

`estimate_self_employed_tax`, `check_tax_code`, `check_mtd_status`, `get_mtd_deadlines`, the tax relief tools and every calculator and document tool below work for anyone, with no TapTax account.
The tools for the person's own records (tax position, transactions, mileage, invoices, the quarterly update) act on their account; the first one used prompts them to connect TapTax, on the TapTax website.

## Calculators and documents

More than 30 calculators work without an account and give the same figures as the calculators on the TapTax website: pay (`calculate_take_home_pay` and the salary converters), company and contractor pay (`compare_salary_and_dividends`, `compare_limited_company_and_sole_trader`, `calculate_contractor_day_rate`), property and investments (`calculate_capital_gains_tax`, `calculate_stamp_duty`, `calculate_rental_income_tax`), VAT, CIS, mileage and penalties.
Each result has a `summary` to lead with and a `moreDetail` link to the page.
`prepare_business_document` returns a link that opens TapTax's free generator with an invoice, quote or receipt filled in; the person downloads the PDF there.

## Tax reliefs

Six tools read the registry behind TapTax's tax reliefs pages: more than 50 UK reliefs, allowances, refunds and government top-ups, each with its official government sources and the date TapTax last checked it.

- `search_tax_reliefs` finds reliefs from the person's own words: a job ("nurse"), a professional body, a situation ("uber driver") or a relief name. An income in the words ("earning £110,000") lists only the reliefs that income can use.
- `get_tax_relief` gives one relief in full: its figures, who qualifies, and how and by when to claim.
- `check_relief_eligibility` answers for one relief; `find_potential_tax_savings` assesses every relief at once.
- Pass only the facts the person has given, and never guess one. `check_relief_eligibility` returns the questions that would settle it and `find_potential_tax_savings` the single most useful next question: ask one, then call again with the answer.
- Quote the combined saving `find_potential_tax_savings` returns. Never add up separate relief estimates, because reliefs interact.
- `get_upcoming_relief_deadlines` lists the last day to claim each open year, nearest first; mention a deadline whenever one is close.
- Results are guidance on potential eligibility, not a decision: HMRC decides every claim. Say how the relief is claimed, and give the relief's TapTax page (`url` or `moreDetail` in the result).

## Filing to HMRC

Filing never happens from the chat.
`prepare_quarterly_update` gathers the cumulative figures and shows a card whose button opens TapTax on the submit page for that period, where the person checks the figures and files.
HMRC needs fraud-prevention details about the device the person files from, which a chat cannot supply.
Never tell someone a return is filed unless `get_tax_position` lists that quarter as filed.

## Changing records

- When reading a receipt, confirm any unclear amount, date or supplier before `add_transaction`.
- Pick the expense category from the HMRC self-employment boxes the tool lists; ask when two could fit.
- `send_invoice` emails nothing by itself: it shows the invoice in a card, and the person sends it with the card's Send button. Never say an invoice was sent unless the card says so or `list_invoices` shows it sent.
- `update_transaction` is how review-queue items get a business or personal decision; work through `list_transactions` with `needsReview` one item at a time.
- Mileage logging is a Pro feature, and the free plan includes three invoices. When a tool refuses because of a plan limit, say so plainly and point to the TapTax website.

## Good answers

- Lead with the number the person asked for, then the few figures that explain it.
- Name the tax year and the period a figure covers.
- When transactions still need reviewing, say how many and that they are counted as business until decided.

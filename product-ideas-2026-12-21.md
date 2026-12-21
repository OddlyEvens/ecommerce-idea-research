# Product Idea Research — Week of 2026-12-21 (run 23)

## Executive summary

- **Evidence mode: B.** STEP 0 was run first, before any research. `example.com` and
  `en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND` — **the fifth consecutive run of
  DNS-level refusal**, stable and unchanging. No retries, no curl, no direct HTTP.
- **The four-way 13 ceiling broke.** **ID 037 — an MTD for Income Tax "year-end items" register and
  quarter-to-annual reconciliation workpaper — scores 14, the project's first.** It is also the first
  row whose defect is *structural to a statutory design* rather than a vendor bug, which is why it is
  the first candidate ever to survive the defensibility test.
- **The deep-dive slot is filled for the first time in four runs, by rule rather than by stretch.**
  Runs 20–22 each left it deliberately empty and said so; this run did not have to.
- **Two other candidates cleared the evidence bar and were killed by that same test, both at 10** —
  a MYOB inventory out-of-balance diagnostic (MYOB's free Company Data Auditor already detects it)
  and an AU Payday Super receipt-lag monitor (Xero already ships the receipt date; the ATO supplies
  an error-based safe harbour). Both are recorded as negative findings so run 24 does not re-open them.
- **The defect-direct defensibility rule is now 5-for-5 at changing an outcome**, and this run it
  returned its first *mixed* verdict rather than a kill — which turns out to be the signal worth chasing.

---

## Deep Dive of the Week — ID 037

**MTD for Income Tax "year-end items" register + quarter-to-annual reconciliation workpaper for UK
practices.** Composite **14** (Demand 4 / Whitespace 3 / Feasibility 4 / Monetization 3).

**The defect.** MTD for Income Tax went live April 2026. Quarterly updates transmit **summary totals
only**. AccountingWEB names the consequence in its own headline and states the mechanism: *"While
this trimmed-down structure keeps quarterly MTD submissions straightforward, it creates a major blind
spot for the annual tax return"*, and proposes *"a clearly labelled 'year-end items' category for
transactions excluded from quarterly reporting but requiring later review"*
([accountingweb.co.uk](https://www.accountingweb.co.uk/tech/accounting-software/mtd-software-blind-spot-creates-year-end-headache-for-firms)).
A second domain quantifies it: *"39% of HMRC approved MTD software cannot file vital year end
report"*, and *"one in 10 will not offer year-end report functionality"*
([allinaccountancy.co.uk](https://www.allinaccountancy.co.uk/post/39-of-mtd-software-not-able-to-file-year-end-report)).
A third, non-commercial, corroborates: some products are *"not able to support filing of the year-end
tax return"* ([litrg.org.uk](https://www.litrg.org.uk/tax-nic/making-tax-digital-income-tax/choosing-making-tax-digital-software)).

**MVP — five features.** (1) A **year-end items register**, per client and business source, capturing
in-year the items excluded from quarterly updates but which still hit the final return (accruals,
prepayments, capital allowances, private-use and home-office apportionments, disallowables, stock),
each tagged to the quarter it arose in. (2) A **quarter-to-annual reconciliation**: sum-of-four-filed-
quarters versus final annual figures per box, every difference explained by a register item — the
artefact that closes the named blind spot. (3) An **out-of-scope income checklist** (savings interest,
dividends, other income), which GOV.UK confirms *"still has to be included in the year-end return"*
([gov.uk](https://www.gov.uk/guidance/use-making-tax-digital-for-income-tax/submit-your-tax-return))
but the quarterly cycle never sees. (4) An **exportable adjustment schedule** (CSV/PDF) the firm keys
into whichever recognised filer it uses. (5) A **portfolio view** of which clients have a complete
register versus open items.

**Stack.** Next.js or SvelteKit on Vercel, Postgres (Supabase) with row-level security, magic-link
auth, CSV in/out, server-side PDF. **No HMRC integration, no recognition, no filing** — a deliberate
choice that keeps it inside this brief's no-regulatory-hurdle rule *and* is its moat against the filers.

**First acquisition channel: AccountingWEB itself** — the blind spot was named there, and its Any
Answers threads are the warmest identifiable audience this project has found. The wedge is a free
quarter-to-annual reconciliation spreadsheet posted into that community; ICAEW/ATT/AAT second.

**Benchmarked price: £3–£5 per client per month, or ~£49/mo for an unlimited-client practice tier.**
Anchored on prices actually seen this run: Clearbooks **£3/client/mo** non-VAT and **£50/mo**
unlimited ([clearbooks.co.uk](https://www.clearbooks.co.uk/accountants/unlimited-mtd/)); Xero Simple
**£7/mo**; QuickBooks Ledger **£3+VAT/mo**; Dext Solo **£12.50/mo for five licences**
([dext.com](https://dext.com/uk/mtd-it/pricing-guide)); AATAX **£5/client/year**
([getapp.com](https://www.getapp.com/all-software/a/aatax/)). The practice tier is the right shape:
pain scales with portfolio size, and per-client pricing on a companion tool invites the "why am I
paying twice" objection.

**Biggest risk — timing, not competition.** The first MTD final return is not due until **31 January
2028**. The year-end gap is therefore a problem firms can currently postpone, which both explains why
nobody has built the workpaper and gives the recognised filers (TaxCalc, MTD Companion, IRIS, Sage) a
long, well-funded runway to add a workpaper export and make this a feature rather than a product.

---

## This week's validated ideas

| ID | Idea | D | W | F | M | Comp | Evidence (Mode B — search-result text only) |
|----|------|---|---|---|---|------|---------------------------------------------|
| **037** | MTD year-end items register + quarter-to-annual reconciliation workpaper (UK practices) | 4 | 3 | 4 | 3 | **14** | AccountingWEB names the blind spot and its mechanism; allinaccountancy quantifies **39%** of approved software unable to file the year-end report; LITRG corroborates independently. Defensibility **mixed**: ICAEW confirms recognised software handles year-end *filing*, but **MTD Companion's FAQ concedes it *"doesn't currently export working papers from the app"*** ([mtd.tax](https://mtd.tax/faq.html)) and **TaxCalc's filer stops at quarterly updates** ([taxcalc.com](https://www.taxcalc.com/mtdQuarterlyFiler)). |
| 035 | MYOB AccountRight inventory out-of-balance diagnostic (date-walk + cause classifier) | 3 | 2 | 3 | 2 | **10** | MYOB moderator confirms the manual method — *"change the As Of date to a point where the Out of Balance condition does not exist... identify the date when the condition was introduced"* ([myob.lithium.com](https://myob.lithium.com/discussions/sales_and_purchases/out-of-balance-inventory-value/653382)); Datapel's workaround *"MAY NOT work and depends on the MYOB item configuration"*; Accountagility publishes a fix guide. **Killed: MYOB's free Company Data Auditor already detects it.** |
| 036 | AU Payday Super receipt-lag / SG-charge risk monitor | 4 | 1 | 2 | 3 | **10** | MYOB board: *"the super fund didn't receive the payment until 10th July, thus the funds were sitting with presumably the clearing house for 3 - 4 days"*; Xero product-ideas: a clearing house holding to day 5 *"uses up most of the 7-business-day window"*. **Killed: Xero already ships the `Sent To Fund` receipt date, and the ATO's own guidance says if *"no errors have been received, you can assume the amount was received by the fund on time."*** |

Nothing was padded in: three candidates cleared the bar, two are recorded as do-not-builds.

---

## Top 10 backlog snapshot

| Rank | ID | Idea (short) | Composite | Status |
|------|----|--------------|-----------|--------|
| 1 | **037** | MTD year-end items register + reconciliation workpaper | **14** | New + Deep-Dived (2026-12-21) |
| 2 | 030 | UK ERS annual-return duty detector + 6 July nil-return watchdog | 13 | Strengthened + Deep-Dived |
| 3 | 029 | Correct-PAPDIS pension contribution file builder | 13 | Strengthened + Deep-Dived |
| 4 | 025 | Leave-liability provision report + journal generator (Xero Payroll) | 13 | Strengthened + Deep-Dived |
| 5 | 017 | Customer-specific price lists bridge (QBO + Xero) | 13 | Re-scored + Deep-Dived |
| 6 | 027 | CIS300 pre-filing checker + nil-return watchdog | 12 | Score held (2026-12-14), Deep-Dived |
| 7 | 006 | Auto-renewal "click-to-cancel" monitoring + evidence archive | 12 | Deep-Dived ×2 — **retirement candidate** |
| 8 | 031 | UK ATED relief-declaration watchdog | 11 | New (2026-12-07) |
| 9 | 032 | Tenant-ledger extraction extension (Buildium / MRI Palace) | 11 | New (2026-12-07) |
| 10 | 034 | MYOB AccountRight job-costing gap-filler | 11 | New (2026-12-14) |

**Housekeeping.** **ID 028 marked Stale** (four weeks old at composite 11; two readings of the rule
conflicted, resolved on first-seen, as it is a flat do-not-build either way). **Active rows: 28.**
**ID 006 remains the standing retirement nomination**, carried forward untested.

---

## Risks and watch-outs

- **ID 037's practitioner-voice leg is title-only and UNREAD.** Four AccountingWEB Any Answers threads
  surfaced this run and **not one was opened**. Run 22's own rule is that Any Answers practitioner
  text is the only AccountingWEB content that has ever carried a row, so this 14 rests partly on trade
  journalism. **If those threads corroborate, the row is a 15; if practitioners shrug the gap off as a
  2028 problem, it falls to 13.** This is run 24's first and highest-value task.
- **A structural gap invites a structural fix.** ID 037's defect belongs to HMRC's design, not one
  vendor. No single competitor can patch it away — but it closes wholesale if HMRC or the filers
  standardise a year-end items concept.
- **Willingness-to-pay remains unobtainable under Mode B — now 0-for-3.** A Chrome Web Store review
  probe returned only paywall grumbles. The method is retired. **No price in this report is a
  willingness-to-pay figure**; every one is a competitor's published list price.
- **Date-check everything on vendor boards.** The ServiceM8 invoice-export complaint is ~5 years old
  and the MYOB `/idea/` hit was 11 years old with 14 votes. Age is this channel class's main hazard.
- **No guaranteed-income claim is made or implied.** Every demand and pricing statement above traces
  to a cited link seen in a search result this run; none was read as a full page.

# Product Idea Research — Week of 2026-12-28 (run 24)

## Executive summary

- **Evidence mode: B (WebFetch UNAVAILABLE — sixth consecutive run).** Step 0 was run first:
  `example.com` and `en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND`, i.e. DNS-level
  refusal by the session's network allowlist. Per the brief, no retries and no curl fallback — the
  whole run is WebSearch-only. **Six identical failures now; this needs an allowlist change, not
  another retry.**
- **Zero new ideas cleared the bar this week, and that is reported rather than padded.** Five
  candidate veins were researched and **four were killed outright on defensibility** — in each case
  the product was already built and findable in a single query. The brief's instruction to report
  fewer honestly is being taken literally.
- **The run's value came from the priority task instead, and it paid off: ID 037 is now the
  project's first composite 15.** Run 23 shipped it at 14 with one stated caveat — its
  practitioner-voice evidence was title-only and unread. Those threads were read this week and they
  corroborate, *and they sharpen the defect*: the year-end facility in recognised MTD software
  covers **tax** adjustments but not **accounting** adjustments (accruals, prepayments, stock,
  depreciation). Demand 4 → 5.
- **ID 027 rose 12 → 13 on a quantified arithmetic defect**, salvaged from one of the killed veins:
  Xero computes the CIS deduction on the gross invoice rather than net of retention, with the
  user's own worked example and a per-invoice manual-journal workaround.
- **No deep dive — the slot had zero eligible candidates for the third time.** Everything at
  composite 12+ is already dived; the highest never-dived rows sit at 11. This is now diagnosed as
  a structural problem with a recommended fix (below), not reported as routine.

## Deep Dive of the Week

**None — declined, with reasons.** By the letter of the brief the slot goes to the highest-composite
row never deep-dived. Every row at 12 and above is dived: ID 037 (15), ID 027 (13), IDs 029/030/025/017
(all 13), ID 006 (12). The highest never-dived rows are a **three-way tie at composite 11** — ID 031
(ATED relief watchdog), ID 032 (property-software ledger extraction extension), ID 034 (MYOB
job-costing gap-filler). Two of the three have already failed a defensibility test in an earlier run,
so diving one would be padding by this project's own standard.

**The underlying cause is arithmetic, not bad luck.** Rows enter the backlog at 10–11 and get dived
the moment they reach 13+, so the never-dived population is permanently the bottom of the list while
the top is permanently exhausted. The slot has now been declined in 3 of the last 7 runs.
**Recommendation for run 25: lower the dive floor to 11 and dive ID 032** — it is the only
never-dived row in one of the brief's preferred categories (browser extension) in a backlog
otherwise saturated with UK/AU accounting SaaS. Category concentration is now a bigger risk to this
research than any individual row's score.

## This week's findings

No new rows. The two material changes are re-scores of existing rows on genuinely new evidence.

| ID | Idea | D | W | F | M | Composite | Change | Evidence (Mode B) |
|----|------|---|---|---|---|-----------|--------|-------------------|
| 037 | MTD for Income Tax "year-end items" register + quarter-to-annual reconciliation workpaper (UK practices) | 5 | 3 | 4 | 3 | **15** | **12→15 over two runs; Demand 4→5 this run** | Practitioner with 31 March year-ends reports **a manual year-end adjustment appears necessary** and that the year-end *"fudging" just has to be captured somewhere*; commenters on two threads state the *"'end of year' adjustments don't seem to include routine accounting adjustments like accruals and prepayments, only tax adjustments"* ([any-answers/mtd-for-income-tax-beta-be-aware](https://www.accountingweb.co.uk/any-answers/mtd-for-income-tax-beta-be-aware), [any-answers/mtd-how-is-it-going-to-work](https://www.accountingweb.co.uk/any-answers/mtd-how-is-it-going-to-work)). Software provider told a client to park a van purchase under *"non-MTD items"* ([accountingweb.co.uk](https://www.accountingweb.co.uk/tech/accounting-software/mtd-software-blind-spot-creates-year-end-headache-for-firms)). Fourth domain: AAT members keep accruals/prepayments in loose spreadsheets — *"Do you have separate excel files containing such information?"* ([forums.aat.org.uk](https://forums.aat.org.uk/Forum/discussion/443118/accruals-prepayments)) |
| 027 | CIS300 pre-filing checker + nil-return watchdog for UK construction contractors on Xero | 4 | 3 | 3 | 3 | **13** | **12→13; Demand 3→4** | Contractor: Xero takes CIS off the **gross**, not net of retention — *on a £250 invoice with 3% retention (£7.50), CIS should be £48.50 on £242.50, but Xero takes £50* — workaround is a manual journal **per invoice**, *"very time consuming with a large volume of invoices"* ([productideas.xero.com](https://productideas.xero.com/forums/939198-for-small-businesses/suggestions/46612057-cis-deduction-after-retention-subcontractor-invo)). Separate thread: credit notes across CIS labour+materials miscompute suffered, and **Xero Support's own workaround is to split the invoices** ([productideas.xero.com](https://productideas.xero.com/forums/967133-reports-tax/suggestions/48994700-uk-cis-suffered-report-correct-xero-to-allocate-c)). Second domain: practitioner text on suffered-to-PAYE journals, noting suffered is *"automatically calculated based on your bank rec, so the invoicing side has to be right first"* ([accountingweb.co.uk](https://www.accountingweb.co.uk/any-answers/cis-sufered-xero)) |

### Competitive teardown of the four killed veins

| Vein | Real alternatives found | Price seen | Verdict |
|------|------------------------|-----------|---------|
| Construction retentions tracker | **Retention Track** (listed on the Xero App Store, two-way sync of invoices/credit notes/retention amounts); **Payapps**; free 14-column retention-release templates | Payapps **£199 and £699/mo + VAT**; Retention Track price not published | **DEAD** — incumbent above, free templates below |
| UK leasehold service-charge accounts | `servicechargesorted.co.uk`, `marklet.io`, `levyboard.co.uk`, `blockmanagementcompany.co.uk` | none published in results | **DEAD** — four vendors, and *every* source was vendor marketing: zero buyer voice |
| Xero Projects ↔ payroll labour cost | Xero itself; `livecosts`, `getcheetah`, `kenomont`, `jacrox`, `heyfield` | none verified | **DEAD** — Xero has **shipped** project-time-into-timesheet (AU first, UK/NZ following) |
| Small-law-firm SRA client-account reconciliation | `accountsforlawyers.co.uk`, `writford.co.uk`, `safeheld.com`, `matterly.click`, `adjurn.app` + free 3-way Excel templates | none published in results | **DEAD** — five vendors in the slot; **statute-first now 0-for-7** |

A fifth vein, **ServiceM8 invoice-level export** (carried from run 23), closed in one query:
**Wink Reports** already builds line-item reports with Xero integration, described only as *"on the
pricy side"*, and the underlying request is **~5 years old**.

## Current top-10 backlog snapshot

| Rank | ID | Idea | Composite | Status |
|------|----|------|-----------|--------|
| 1 | 037 | MTD IT year-end items register + reconciliation workpaper | **15** | Strengthened, Deep-Dived |
| 2 | 027 | CIS300 pre-filing checker + nil-return watchdog (Xero) | **13** | Strengthened, Deep-Dived |
| 3 | 029 | Correct-PAPDIS pension contribution file builder | **13** | Strengthened, Deep-Dived |
| 4 | 030 | ERS annual-return duty detector + 6 July nil-return watchdog | **13** | Deep-Dived |
| 5 | 025 | Leave-liability provision report + journal generator (Xero Payroll) | **13** | Strengthened, Deep-Dived |
| 6 | 017 | Customer-specific price lists bridge (QBO + Xero) | **13** | Deep-Dived |
| 7 | 006 | Auto-renewal / click-to-cancel monitoring + evidence archive | **12** | Deep-Dived |
| 8 | 031 | UK ATED relief-declaration watchdog | **11** | New |
| 9 | 032 | Property-software tenant-ledger extraction extension | **11** | New — *never dived* |
| 10 | 034 | MYOB AccountRight job-costing gap-filler | **11** | New |

## Risks and watch-outs

- **The real competitor for ID 037 is Excel, and it is free.** The same AAT evidence that proves
  practitioners do this manually also proves the substitute costs nothing. This caps Monetization at
  3 and is the row's binding constraint, not its demand.
- **ID 037 has a stated escape hatch.** A commenter proposes posting a **fifth update after Q4** to
  carry final adjustments — a workaround that removes the need for any tool. Another practitioner
  holds that quarterly filing *"doesn't really create extra work, it just spreads it"*. Both are
  recorded against the row.
- **The filing layer around ID 037 is closing.** Xero's MTD IT tax return is live for beta customers
  and TaxCalc shipped a Summer 2026 release. The workpaper layer is still nobody's product, but the
  adjacent products are moving.
- **ID 027's headline defect is ~3 years old** and was not confirmed against current Xero this run.
  No result showed it fixed; none showed it persisting. Demand is held at 4, not 5, for this reason.
- **Whitespace was over-read in four of five veins this week.** The giveaway, now a standing rule:
  in three of the four kills, *every* supporting demand source was itself a vendor selling the
  alternative. If most of your demand evidence sells a competing product, you have found a market,
  not a gap.
- **Mode B still cannot surface willingness to pay** (0-for-3, method retired) and has now also
  failed the brief's own generic `"I wish there was"` phrasings. Every usable price anchor this
  project has ever found came from a competitor's published price page.
- **No income or profit claim is made here.** Every demand and price statement above traces to a
  cited link seen in a search result this run; none was read as a full page, because WebFetch was
  unavailable.

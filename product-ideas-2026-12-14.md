# Product Ideas — Week of 2026-12-14 (run 22)

## Executive summary

- **Evidence mode: B (WebSearch-only).** Step 0 ran first: `example.com` and
  `en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND`. That is the **fourth
  consecutive run** with a DNS-level egress block, and the failure mode has been
  identical for four runs. No retries, no curl.
- **One new idea clears the evidence bar this week, not four to six. That is the honest
  count and it is reported rather than padded.** Five other candidates were taken to a
  verdict and closed; two were parked.
- **The one new row, ID 034 (MYOB AccountRight job-costing reporting), scores 11 — and it
  was killed by the defensibility test the project installed last week.** Demand is strong
  and moderator-confirmed across four domains; whitespace is **1**, because a third-party
  add-on that MYOB's own forum recommends already sells exactly this.
- **No deep dive. The slot had zero eligible candidates** — every row at 12 or 13 is
  already dived and nothing never-dived scores above 11. Run 21 predicted this outcome
  precisely.
- **Two process results worth more than the row:** a **new working vendor board**
  (`community.myob.com`), and **statute-first sourcing going 0-for-6**, which is now a
  rule rather than an observation.

## Deep Dive of the Week

**None — and this is a decision, not an omission.** The brief's rule is to dive the
highest-composite row not yet marked Deep-Dived. The backlog's ceiling is 13 and all four
rows there (030, 029, 025, 017) are dived; both rows at 12 (027, 006) are dived; the
highest never-dived row is **11**. ID 034 arrived at 11 and did not change this.

Diving an 11 would be manufacturing depth for a row whose own note reads *do not build*.
Run 14 set the precedent of saying so plainly; it is followed here. The dive slot
reopens the moment any row reaches 12.

Housekeeping in its place: **ID 030's Status cell has been corrected** to record the
2026-12-07 deep dive, which run 21 carried out but never wrote into the row.

## This week's validated ideas

| ID | Idea | Scores (D/W/F/M) | Composite | Mode | Evidence (independent domains) | Verdict |
|----|------|------------------|-----------|------|-------------------------------|---------|
| 034 | MYOB AccountRight job-costing reporting gap-filler — header-job P&L rollup, multi-year job P&L, "transactions missing a job code" exception report | 4 / 1 / 3 / 3 | **11** | B | `community.myob.com`: moderator confirms *"the report won't list each item separately if the same Account/Job is used"*, called *"a big problem in the capability to report on jobs"* and a regression (*"old versions of MYOB allowed this detail"*); *"no such animal in MYOB reports"* for listing transactions missing a job code; *"you can only run a P&L by 'DETAIL' job, header jobs don't appear in the list"* — that user **built an Excel report as a workaround**; multi-year totals need users to *"save reports to Excel and add two or three financial years together"*. `capterra.com` (MYOB Business): *"for any jobs with Work Breakdown Structure requirements it comes up short and becomes a limiter for the company"*, *"Not the best for Job costings"*, *"just getting basic reports is nigh impossible"*. `techradar.com`: reporting *"basic in design and limited in customisation"*. | **Do not build.** Whitespace 1. |

### Competitive teardown — ID 034

- **BI4Cloud** — the killer, and it was **recommended by MYOB's own forum reply inside one
  of these very threads**. Does job analysis, actuals-vs-budget, WIP tracking and detailed
  job P&L: the row's entire scope. Pricing seen in snippets: **A$40/mo entry**
  (`getapp.com.au`); tiers **A$20 / A$40 / A$60 / A$132 per user/mo**
  (`softwareadvice.com`); a conflicting **$17/mo** (`slashdot.org`). The listings disagree
  on currency and tiers, so the band is the finding, not the number.
- **MYOB's own upsell ladder** — Ostendo, Exo and Advanced, pitched by MYOB for *"those who
  want a solution all in the one app."*
- **The gap that remains** is only the missing-job-code exception report (*"no such
  animal"*). Too small to be a product. Recorded so it is not rediscovered as one.
- Price anchor for the buyer's budget: job tracking is tier-gated to **MYOB Business Lite
  ~A$35/mo**; the **A$11 Solo plan is invoicing only** (`merchantcompare.com.au`).

## Revisited: ID 027 held its 12

Run 21's new standing rule — *query the duty/defect directly, not the incumbents by name* —
was applied to **ID 027 (CIS300 pre-filing checker)** for the first time. **The 12
survived.** No tool was found that independently recomputes the CIS300 before filing.

Two counterweights were found and are recorded rather than buried: **Xero's own CIS audit
report** *"breaks down how the figures in a monthly return are made up"* with drill-through
to the related bill (`blog.xero.com`) — the nearest thing to a pre-submission check; and
**Maxton Software** sells a *"CIS 300 Monthly Return Online Filing"* module building the
return XML for GovTalk — but that is a filer, not a checker. Whitespace held at 3 because
neither recomputes the return independently nor flags the materials-only omission, which
is the row's actual artifact.

## Top-10 backlog snapshot

| Rank | ID | Idea (abbreviated) | Composite | Dived? |
|------|----|--------------------|-----------|--------|
| 1 | 030 | ERS annual-return duty detector + 6 July nil-return watchdog (UK) | 13 | Yes (12-07) |
| 2 | 029 | Correct-PAPDIS pension contribution file builder (UK payroll) | 13 | Yes (11-23) |
| 3 | 025 | Leave-liability provision report + journal generator (Xero Payroll) | 13 | Yes (11-02) |
| 4 | 017 | Customer-specific price lists bridge (QuickBooks Online + Xero) | 13 | Yes (08-31) |
| 5 | 027 | CIS300 pre-filing checker + nil-return watchdog (**held this run**) | 12 | Yes (11-16) |
| 6 | 006 | Auto-renewal / click-to-cancel monitoring + evidence archive | 12 | Yes (×2) |
| 7 | 020 | CAM / NNN annual reconciliation statement generator | 13 | Yes (09-07) |
| 8 | 001 | Honest accessibility scan + platform fix pack | 12 | Yes (07-31) |
| 9 | 010 | Prop 65 warning audit + per-SKU determination register | 12 | Yes (08-10) |
| 10 | 021 | Carrier commission-statement reconciliation (insurance) | 12 | Yes (10-05) |

**Structural fact this table shows: the entire top 10 is dived.** Everything never-dived
sits at 11 or below, including this week's ID 034.

## Risks and watch-outs

- **The ceiling has not moved in four runs and the 12-band is nearly empty** (two rows, both
  dived). Four consecutive runs have produced rows at 10–11 only. The backlog is not short
  of ideas; it is short of ideas that survive a competitor check.
- **Defensibility, not demand, is the binding constraint — now confirmed three times.** The
  rule killed ID 028 (run 21), capped ID 031 (run 21), and killed ID 034 on arrival (this
  run). Demand evidence has been abundant in every one of those cases.
- **Statute-first sourcing is 0-for-6.** The BiK dual-running park failed the same way the
  five before it did: abundant law-firm and vendor commentary, zero buyer voice. Treat this
  as a rule now.
- **Brief-scope risk, newly seen:** the dental vertical had the best multi-product complaint
  voice of the entire Capterra sweep and had to be killed anyway, because the reports in
  question are patient and marketing lists — **PHI, i.e. HIPAA, which the brief excludes.**
  Good evidence does not override scope.
- **Mode B's one demonstrated blind spot is unchanged after 22 runs:** it cannot surface a
  person saying they would pay. Run 21's exact-phrase attempt failed outright; nothing this
  run contradicts that.
- **Do not read the Capterra category averages as demand.** Veterinary's *Data Import/Export
  3.3/5* is an aggregate, not a complaint, and must never be scored as one.
- **No income or profit claims are made here.** Every price above is a figure actually seen
  in a search result and is attributed; the BI4Cloud figures conflict across listings and
  are reported as a band for that reason.

**Word count: ~1,180.**

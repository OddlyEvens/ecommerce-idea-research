# Product Ideas — Week of 2026-11-30 (run 20)

## Executive summary

- **Evidence mode: B (WebFetch UNAVAILABLE).** Step 0 ran first: `example.com` and `en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND`. Same DNS-level refusal as last week — **the block is persistent, now 20 runs out of 20.** No retries, no curl.
- **One new scored idea, not four to six — said plainly rather than padded.** Twenty-one queries produced **ID 030** (ERS annual-return watchdog, composite 12). Five leads were killed outright; one was parked with its unfinished question named.
- **Last week's single deciding question was answered, in its row's favour.** Xero's UK payroll API *does* expose pension detail at line level, so **ID 029 rises 12 → 13** — the flattening is a defect in the export, not the data.
- **A new primary-source channel opened, and it changed a score in the same hour it was found:** First-tier Tribunal penalty appeals at `caselaw.nationalarchives.gov.uk`. Named parties, dated penalties, failed excuses — including a **2026** judgment, the most recent hard evidence this project has cited.
- **The deep dive's own pre-dive check argued against it, and that is in the write-up.** The Pensions Regulator already sends the reminder ID 028 would sell, free. The row survives on *who* the reminder reaches, not on its absence.

## Deep Dive of the Week — ID 028: AE re-declaration-of-compliance watchdog

Selected by rule as the highest-composite row never deep-dived. ID 028 and the new ID 030 tied at **12** with Whitespace 2 each, so week 8's whitespace rule could not separate them; week 19's secondary tie-break (demand strength, then recency) resolved it to **028**, 4 vs 3.

**The mechanism, now confirmed from the regulator itself rather than a competitor's manual.** TPR states employers must re-declare **within five calendar months of the third anniversary of their duties start date**, that the deadline **"does not change according to the re-enrolment date you chose"**, and that a re-declaration is due **whether or not there is anyone to re-enrol** ([TPR](https://www.thepensionsregulator.gov.uk/en/employers/re-enrolment/i-am-or-will-be-an-employer-with-staff-to-put-back-into-my-scheme/complete-your-re-declaration-of-compliance-by-your-deadline)). Payroll software prompts on the *chosen* re-enrolment date; the penalty attaches to the *fixed* one.

**MVP (5 features), deliberately with no integration and no filing:**
1. **Deadline engine.** Enter each client's duties start date; compute every re-enrolment window and the fixed re-declaration deadline, rolling later cycles from the previous re-enrolment date. A unit-test suite of TPR's worked examples is written first — this is the whole correctness surface.
2. **Portfolio dashboard + agent-side escalation.** Client, cycle, window, deadline, days left, filed Y/N. Emails at 6, 3 and 1 months and 1 week — to the practice, the channel TPR never uses.
3. **Nil-case flag.** Marks clients with nobody to re-enrol as *still must file*.
4. **Filed-evidence log.** Date, filer, TPR confirmation reference, attachment.
5. **28-day penalty-review countdown.** Starts on a recorded penalty-notice date — it exists because of a real loss (below).

**Stack Claude would build:** Next.js (App Router) + TypeScript on Vercel; Supabase for Postgres, auth and per-practice row-level security; calendar-month date arithmetic; Vercel Cron → queue table → Resend for mail; CSV client import. **No Xero/BrightPay API and no government endpoint** — the platform dependency that killed ID 011 is designed out, and lodgement is deliberately out of scope.

**First acquisition channel:** a free public **re-declaration deadline calculator** (staging date in, exact deadline out, plus the "it does not move with your chosen re-enrolment date" warning), SEO'd against the already-indexed AccountingWEB threads on re-declaration penalties, with the tracker as the paid upgrade. The free tool is the demo.

**Benchmarked price: £10–£20/mo per practice** for ~25 clients, tiering by client count. Anchors seen this run: **PensionSync "from £5+VAT/mo"**, priced by scheme count (its own Xero quick-start guide); **Xero's workplace-pension plans at £3.90/mo for 6 months then £39/mo** (Xero's UK page, possibly out of date). One avoided **£400** penalty covers a year at £20/mo.

**The single biggest risk, stated against the idea: TPR already runs this alert service for free.** The tribunal record shows an initial letter *"some 8 months before the deadline"* and a second *"act now"* reminder ~3 months out, and TPR now sends **SMS reminders** *"only where our records show they have yet to complete and submit their re-declaration"* ([TPR](https://www.thepensionsregulator.gov.uk/en/ae-questions-and-answers/re-enrolment/did-you-receive-a-text-message-from-us)). That cut Monetization 3 → 2. The honest counter: those go to the **employer**, not the agent who files — and *Mill Hill Motors Ltd v TPR* **[2024] UKFTT 408 (GRC)** was penalised on 24 Oct 2023 for an early-August deadline and did not file until **6 December 2023**, having had both letters. So the pitch is "the warning goes to your client, not to you" — thinner than last week assumed. Secondary risk: an AccountingWEB voice shows a prior accountant treating the re-declaration as *"beyond scope of their engagement"*; practices may decline to own a deadline whose ownership creates exposure.

## This week's validated ideas

| ID | Idea | Scores (D/W/F/M) | Composite | Evidence (Mode B) |
|----|------|------------------|-----------|-------------------|
| **030** (New) | ERS annual-return duty detector + 6 July nil-return watchdog for UK accountants | 3/2/4/3 | **12** | **"HMRC do not send reminders or notices to file in respect of these ERS annual returns"** ([shoosmiths](https://www.shoosmiths.com/perspectives/stories/articles/employment-related-securities-returns-6-july-deadline)). £100/scheme automatic, +£300 at 3 months, £10/day after 9; up to £5,000 for inaccuracy. *Talkative Ltd* lost on "didn't know" — prompt filing **"would have saved the company £600"** ([AccountingWEB](https://www.accountingweb.co.uk/tax/hmrc-policy/ers-being-unaware-is-not-a-good-excuse)); confirmed by [RossMartin](https://www.rossmartin.co.uk/sme-tax-news/4103-no-excuse-for-late-filing-of-ers-returns). Schemes take **"up to 2 weeks"** to go active and agents **"need to register ALL schemes online before agents can view them"** — so the product is *discovery*, via the free Companies House API, and HMRC publishes full ODS template specs ([gov.uk](https://www.gov.uk/government/publications/other-employment-related-securities-schemes-and-arrangements-end-of-year-return-template/other-employment-related-securities-technical-note)). **Competitor cut whitespace 3 → 2: Vestd sells accountants "annual returns, EMI notifications and nil returns… tracked against their actual deadlines"** ([vestd](https://www.vestd.com/solutions/accountants)), from £25/mo per Software Advice — but it tracks only schemes it already holds. |
| **029** (Strengthened) | Correct-PAPDIS pension contribution file builder | 4/2/**4**/3 | **12 → 13** | Feasibility up: the UK payroll SDK generated from Xero's own spec defines `DeductionLine` with `DeductionTypeID` + `Amount` on the payslip ([pkg.go.dev](https://pkg.go.dev/github.com/entanglesoftware/xero-go/payrolluk)), and deduction *types* carry pension-related flags ([OdataLink](https://help.odatalink.com/index.php?title=Xero_Payroll_%28UK%29_Endpoint%3A_PayItemsDeductions)). Caveat: Xero's own UK payslip page never surfaced in four queries. PensionSync price unchanged — pricing risk stands. |
| **028** (Re-scored) | AE re-declaration watchdog — **see deep dive** | **4**/2/4/**2** | **12** (recomposed) | Demand up on tribunal primary sources: *Mill Hill Motors* **[2024] UKFTT 408 (GRC)**; *Summerhouse Solutions* **[2026] UKFTT 10 (GRC)**, a £400 appeal lost because the review request fell outside the statutory **28 days**; Practical Law on a £400 appeal dismissed for **no reasonable excuse**. Monetization down: TPR's free letters and SMS. |

## Top-10 backlog snapshot

1. **025** — Xero leave-liability provision + journal generator — **13**
2. **017** — Customer-specific price lists for QBO + Xero — **13**
3. **029** — Correct-PAPDIS pension file builder — **13** ↑
4. **030** — ERS annual-return watchdog — **12** (new)
5. **028** — AE re-declaration watchdog — **12** (deep-dived)
6. **027** — CIS300 pre-filing checker — **12**
7. **006** — Click-to-cancel cancel-flow monitoring — **12**
8. **012** — Google review disappearance archive — **12**
9. **026** — AU portable long service leave returns — **11** (newly Stale)
10. **002 / 014 / 009 / 022 / 007** — all **11**, all Stale

**Housekeeping:** **ID 003 retired** on week 19's standing nomination (composite 12, Whitespace 1, flat do-not-build since 2026-09-21). **ID 026 marked Stale**, exactly as week 19 predicted. Active rows: **23**. Ceiling back to **13**, now three-way.

## Risks and watch-outs

- **One new row, and its weakest dimension is the one that matters most.** ID 030's demand sits at 3 because every source is adviser or law-firm commentary plus a tribunal case — **no accountant was found saying they would pay.** Tribunal judgments prove a penalty bites; they never prove willingness to pay.
- **"No competitor found" twice meant "my query never reached the market."** The ATED lead was parked rather than scored precisely because its competitor query returned only US software. Null results from a misaimed query are not whitespace.
- **A scope rule generalised from killing the Xero AU BAS cluster:** an idea whose value is **lodging** to a government endpoint is out of scope (ATO DSP certification, HMRC recognition). Only **pre-filing computation** and **post-filing evidence** qualify — which is why ID 028 and ID 030 both stop short of filing.
- **Statute-first failed for the third time in two runs** (mandatory BiK payrolling 2027: ten sources, all vendor or firm marketing, no voice). Defect-first produced ID 029 and the usable half of ID 030.
- **Concentration risk is unchanged in category and improved in dependency.** Every row at 12+ is still UK/AU accounting compliance. But ID 030 and ID 028 both run on free public data (Companies House, a date rule) with **no vendor API** — removing the platform risk that killed ID 011.
- **A four-week claim in this file was contradicted by this run and is withdrawn:** `site:reddit.com` returned zero results twice. Reddit reachability under Mode B is intermittent, not unlocked.
- No income or profit claim is made above. Every price and penalty cited was seen in a search result this run and is linked; PensionSync's and Xero's figures are undated or possibly stale.

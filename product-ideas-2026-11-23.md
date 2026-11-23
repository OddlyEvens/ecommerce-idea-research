# Product Ideas — Week of 2026-11-23 (run 19)

**Evidence mode this week: B (WebSearch-only).** WebFetch was re-checked first, as instructed, against
`example.com` and `en.wikipedia.org`. **Both failed at DNS** (`getaddrinfo ENOTFOUND`) — the egress
allowlist still blocks even trivial hosts. No retries, no curl. **19 runs, 19 × Mode B.**

## Executive summary

- **The ceiling came back down, exactly where last week said it might.** ID 027 (CIS300 checker) is
  **re-scored 14 → 12** on the one question week 18 named as decisive: HMRC's position on materials-only
  subcontractors is **genuinely contested**, and the evidence runs *against* the row's premise. You cannot
  sell a pre-filing checker whose core rule its own sources dispute.
- **Two new validated rows, both at composite 12**, and one of them is the best-shaped wedge found in
  several runs: **ID 029**, a corrected-PAPDIS pension file builder, where **Xero's own admin** documents
  the manual workaround and the **incumbent forwards the broken file rather than fixing it**.
- **ID 025 strengthened and now the joint backlog ceiling at 13.** Week 18's open question is answered
  in the row's favour: Xero AU reaffirmed *"Not in pipeline"* on **27 Nov 2025** and has not moved.
- **Only two new ideas, not four to six — reported short deliberately.** Two further leads (US
  escheatment; UK Companies House ID verification) were researched to a verdict and **parked unscored**
  for failing the demand bar. Padding was available; it was declined.
- **A method refinement and a self-correction.** Week 18's best query shape needed a filter (most Xero
  *Not-in-pipeline* items are UI changes no third party can address). And the "cross-view inconsistency"
  this log has asserted for four weeks about SaaS multiples **largely dissolves on unit conversion** —
  my own error, recorded.

## Deep Dive of the Week — ID 029: Correct-PAPDIS pension contribution file builder

**Selected by rule** as the highest-composite row never deep-dived. The slot was a **12–12 tie with
ID 028**; both scored Whitespace 2, so week 8's tie-break could not separate them. A secondary tie-break
is now recorded in the backlog: **demand strength, then evidence recency.** ID 029 wins on both.

**The wedge is a defective export, not a missing feature.** Xero Payroll produces a PAPDIS pension file
for providers, but (a) folds **salary-sacrificed amounts into the employer-contribution field**, and
(b) **omits every scheme beyond the main one**. Three independent domains, verbatim:

- `productideas.xero.com` (**for-accountants-bookkeepers** forum, idea 45926089): *"When you need to
  submit the pension report to the pension provider portal you will need to separate employee and
  employer contribution."*
- `productideas.xero.com` idea 45237451 — **status Not in pipeline, Feb 2026, Xero's own admin**:
  *"If you're using the pension filing report in Xero, only the workplace pension scheme will populate
  the report. We understand some of you have created additional pension pay items, which require manual
  adjustments with your provider."* A user adds: *"XERO is unable to do this and requires manual
  intervention in XERO and at NEST."*
- `accountingweb.co.uk` (*Xero Pension submission to NEST*): NEST rejected a Xero upload on
  duplicate-employee and schedule-mismatch errors and **the poster ended up keying the figures in
  manually**; a reply pins it on the NEST group field being *"case sensitive."*

**MVP — 4 features**

1. **Connect + pull**: OAuth to Xero Payroll (UK); pull a pay run's employees, pay items, pensionable
   earnings and both contribution legs.
2. **Salary-sacrifice splitter**: reclassify sacrificed amounts into the correct employee/employer PAPDIS
   fields instead of lumping them into employer.
3. **Multi-scheme merge**: combine the main scheme with additional pension pay items and contribution
   levels (qualifying- vs all-earnings) into one file, or split per schedule where the provider requires.
4. **Export + pre-flight validation**: emit NEST / People's Pension / Smart Pension CSV, blocking on the
   known rejection causes first — NEST group case-sensitivity, schedule mismatch, duplicate employees.

**Stack**: Next.js on Vercel; Xero OAuth 2.0 with payroll scopes; Postgres (Supabase) for tokens and run
history; server-side CSV generation. No queue, no ML, no infrastructure — a file transformer against a
**published spec**, close to the ideal shape for a non-coder plus AI.

**First acquisition channel**: the two Xero Product Ideas threads themselves (45237451, 45926089) plus
the `accountingweb.co.uk` NEST thread — people who have already described the manual workaround in
writing. Secondary: UK bookkeeping groups at pension-filing time each month.

**Benchmarked price point**: **£12–£19/month per practice**, flat. Anchored on real found numbers:
**PensionSync from £5+VAT/mo** scaling by scheme count; **Xero Payroll £1.50/employee/mo** (£1.00 on
Ultimate); Xero plans **£37–£65/mo**. Price above PensionSync only because this fixes the file rather
than forwarding it; per-practice, not per-employee, to stay clear of Xero's per-employee anchor.

**Single biggest risk — the price floor, not the build.** PensionSync sits at **from £5+VAT/mo** and
owns the provider relationships, and Xero submits directly to NEST and The People's Pension for free.
A £12–19 tool must be worth more than the manual splice it replaces. **The one gating question before
any code: does Xero's payroll API expose per-pay-item pension detail at the granularity the corrected
file needs?** If the API hides what the UI report flattens, the idea is dead. Verdict:
**CONDITIONAL-GO**, gated on that single API check.

## This week's validated ideas

| ID | Idea | D | W | F | M | Comp | Evidence (Mode B) |
|----|------|---|---|---|---|------|-------------------|
| **029** | Correct-PAPDIS pension file builder (salary sacrifice split + multi-scheme merge) for Xero Payroll UK | 4 | 2 | 3 | 3 | **12** | 3 domains; quoted in full in the deep dive above. **Competitor: PensionSync from £5+VAT/mo — but it has no live Xero API connection and ingests the same broken export.** PAPDIS is an **open published standard** (papdis.org 1.0/1.1; Smart Pension + Intuit field specs public). |
| **028** | Auto-enrolment re-declaration-of-compliance watchdog for UK payroll bureaux | 3 | 2 | 4 | 3 | **12** | 2 domains. `accountingweb.co.uk`: a client *"has received a penalty from the Pension Regulators of £400 for not re-declaring in time"*; *"We missed the appeal window"*; the prior accountant *"saw it as beyond scope of their engagement."* `ascendpayroll.co.uk`: **£400 fixed, then daily £50–£10,000**. **Mechanism**: BrightPay's own docs — the deadline *"does not change according to the re-enrolment date you have chosen"*, is **5 months after the 3rd anniversary of staging**, and applies **even with no staff to re-enrol** — while Xero prompts on the *chosen* date. **Competitor query returned nothing: a yellow flag, not good news.** |

**Researched to a verdict and parked unscored — reasoning in `idea-backlog.md`:** US escheatment reporting
(strong statutory structure, but **every source is a vendor or CPA-firm blog** and the rules half is already
free via **EscheatRules.com**); UK **Companies House ECCTA** tracking (**one unverified director blocks the
whole confirmation statement** under amended s853A, but the **18 Nov 2026 backstop has already passed**,
dates conflict, and there is zero practitioner voice).

## Top-10 backlog snapshot

1. **=025** (13) Leave-liability provision report + journal generator, Xero Payroll AU — *Strengthened; gap reaffirmed Not in pipeline*
2. **=017** (13) Customer-specific price lists bridge, QBO + Xero — *Deep-Dived; Whitespace 1*
3. **=029** (12) **Correct-PAPDIS pension file builder — New + Deep-Dived**
4. **=028** (12) **AE re-declaration watchdog — New**
5. **=027** (12) CIS300 checker + nil-return watchdog — ***Re-scored down 14 → 12***
6. **=006** (12) Auto-renewal cancel-flow monitoring + evidence archive — *Deep-Dived*
7. **=012** (12) Google review disappearance archive + appeal pack — *Deep-Dived; API approval near-blocking*
8. **=003** (12) Small-batch maker COGS tracker — *Deep-Dived; do-not-build*
9. **=026** (11) Portable long service leave return generator (AU) — *Re-scored down*
10. **=002, 014, 009, 022, 007, 004, 008, 015, 016, 013** (11) — eleven-way tie, all Stale / negative findings

**Active rows: 23** (+028, +029, −001 retired). **Ceiling: 13.** ID 001 (accessibility scan) retired on
week 18's standing nomination — four months, two downward re-scores, and the category went free.

## Risks and watch-outs

1. **The ceiling reversal is the headline finding, not the new rows.** ID 027 fell 14 → 12 because its
   wedge was an **open** vendor defect resting on a **contested** statutory reading. The durability test
   is the contrast: ID 025's gap has held at *Not in pipeline* for twelve months; ID 027's is still open.
2. **Every top row is now a UK/AU accounting-platform add-on.** That is a concentration risk in the
   method, not a market insight. The non-accounting categories the brief prefers (extensions, templates,
   directories) have produced nothing above 12 in nineteen runs.
3. **ID 029's go/no-go is an API question Mode B cannot answer.** Whether Xero's payroll API exposes
   per-pay-item pension detail decides the idea. Do not write code before checking it.
4. **ID 028 carries a quote that cuts against its own buyer.** *"Beyond scope of their engagement"*
   suggests practices may decline to own this deadline precisely because owning it creates the exposure.
5. **A four-week analytical claim of mine was wrong.** The SaaS-multiple "inconsistency" mostly dissolves
   on unit conversion (**25–45× MRR = 2.1–3.75× ARR**, overlapping Flippa's **2.0–3.5× ARR**); the only real
   gap is revenue vs profit basis.
6. **No income or profit guarantees are made or implied.** Every price and penalty traces to a source seen
   in a search result this run. **Nothing was fetched or read as a full page** — no page is claimed as read.

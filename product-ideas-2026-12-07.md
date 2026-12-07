# Product Ideas — Week of 2026-12-07 (run 21)

## Executive summary

- **Evidence mode: B.** STEP 0 ran first: `example.com` and `en.wikipedia.org` both failed with
  `getaddrinfo ENOTFOUND`. **Third consecutive run blocked, and the third consecutive ENOTFOUND
  (DNS-level refusal) rather than the 403s seen earlier.** No retries, no curl, no direct HTTP.
- **The run's headline is a reversal of last week's deep dive.** ID 028 (auto-enrolment
  re-declaration watchdog) was dived on 2026-11-30 at composite 12. Run 21 found **two named rivals
  shipping its exact feature in their own marketing** — Deadlio and Remindoo, both accountant-facing.
  Whitespace 2 → 1, composite 12 → **11**, verdict **do not build**.
- **ID 030 (ERS duty detector) answered week 20's one deciding question and took the dive slot.**
  The question was whether practitioner voice exists or only law-firm commentary. It exists, on
  AccountingWEB. Demand 3 → 4, composite 12 → **13** — joint ceiling, highest row never dived.
- **Three new rows scored (11, 11, 10) — all below the build threshold, reported as such rather than
  padded upward.** ID 032 is the **first row in six runs from a category the brief prefers**
  (browser extension), breaking a five-run failure streak.
- **The ATED park is closed** — both blockers answered, scored 11 as ID 031. **ID 012 retired** on
  week 20's standing nomination. Active rows: 25.

---

## Deep Dive of the Week — ID 030: ERS annual-return duty detector + 6 July nil-return watchdog

Selected by rule: highest composite in the entire backlog never deep-dived (13). The other three
rows at 13 (029, 025, 017) have all been dived.

**Why it clears the bar.** Any UK company giving shares or options to an employee or director must
register each scheme with HMRC and file by **6 July**, **nil return included, no small-company
exemption**. £100 per scheme automatic, +£300 at three months, +£300 at six. The asymmetry versus
ID 028: **HMRC sends nothing.** And the agent is structurally blind — Crowe states *only the company
can register a plan; ERS agents can only view registered plans*.

Practitioner voice, new this run and the reason the score moved — AccountingWEB Any Answers: a
poster blocked by the client's own login loop was told the client *"must also notify HMRC of the
scheme through their Gateway account, or the agent's online authority won't show the scheme"*, and
that it **took around 45 days to sort out**. ICAEW adds the real stakes: EMI options not notified by
6 July **lose EMI status entirely** — a pure discovery failure.

**MVP, four features:**
1. **Duty detector** — poll the free Companies House API per client for SH01 allotments and
   confirmation-statement share changes; flag clients who may have acquired a reporting duty.
2. **Registration lead-time tracker** — registration takes *"up to 10 days"*, and *"several weeks
   for first-time filers"*; the product chases the client to register, which is the step the agent
   cannot do and cannot see.
3. **Per-scheme 6 July calendar** with the nil-return rule and the penalty cascade stated per client.
4. **ODS return generator** for HMRC's published templates (Other_Grants, EMI, SIP, SAYE) from a
   simple form — HMRC publishes full technical notes per template and warns that mismatched
   formatting means the return *"won't upload."*

**Stack:** Next.js on Vercel; Supabase (Postgres + auth); a Vercel cron job against the free
Companies House Public Data API; ODS written directly from HMRC's template spec; Resend for emails.
**Filing stays manual by design** — the standing rule bars products whose value is lodging to a
government endpoint.

**First acquisition channel:** a free, no-login **ERS duty checker** (enter a company number, get its
share-event history), seeded into live AccountingWEB Any Answers threads on ERS registration and
filing. Deliberately *not* the law-firm/ICAEW seam, which was a dead end for two runs.

**Benchmarked price point:** £15–£25 per month per practice for ~25 clients, or ~£12 per scheme
return. Benchmarked against: Vestd's accountant offering **from £25/mo** (Software Advice, week 20);
UK per-return tax software at **£39–£42 per return** and **£99 for 10 filing credits**; and a £100
automatic per-scheme penalty as the loss being avoided. No income claim is implied.

**Single biggest risk — frequency, not competition.** Most small UK clients never grant shares, so
a practice may have only a handful of affected clients a year; the annual value at risk may be too
small to carry a subscription, and **21 runs have found no accountant saying they would pay.**
Compounding it, the ODS half is now commodity: **Carta** emails a filled ODS (*"review it, add any
missing information and then upload it to HMRC"*) and Vestd tracks schemes it holds. Both share the
limit that is the whole product — **neither can see a scheme it does not hold.** Recorded against my
own best row: part of the voiced pain is HMRC authorisation plumbing, which no software can fix.

---

## This week's scored ideas

| ID | Idea | D | W | F | M | Comp | Key evidence (Mode B) |
|----|------|---|---|---|---|------|----------------------|
| 030 | ERS duty detector + 6 July watchdog (**Strengthened**, 12→13) | 4 | 2 | 4 | 3 | **13** | AccountingWEB: agent authority *"won't show the scheme"*; *"around 45 days to sort out"*. ICAEW: unnotified EMI grants **lose EMI status**. |
| 028 | AE re-declaration watchdog (**Re-scored down**, 12→11) | 4 | 1 | 4 | 2 | **11** | Deadlio: *"Deadlio calculates the next re-declaration deadline."* Remindoo: *"automated pension workflows... track staging dates and re-enrolment windows."* **Both agent-facing — kills the gap.** |
| 031 | UK ATED relief-declaration watchdog (**New**) | 3 | 2 | 3 | 3 | **11** | *D & G Thames Ditton* [2020] UKFTT 489: relief return **325 days late**, unawareness no excuse. GOV.UK: CCOD needs a **paid commercial licence** to sell. Firms charge **£175–£400**. |
| 032 | Browser extension: ledger export from landlord PM software (**New**) | 3 | 3 | 3 | 2 | **11** | Capterra, repeated across Buildium pages: *"Cannot export Tenant Ledgers to Excel"*. MRI Palace: *"cannot export to excell in liquid"*. Open API *"needs a Premium Subscription"* (~$400/mo vs $62 tier). |
| 033 | UK payroll migration YTD extractor (**New**, negative) | 3 | 2 | 3 | 2 | **10** | BrightPay's own support: *"no dedicated 'export for migration'"*. WeMigrate: PAYE-Master *"has no bulk export"* — **but WeMigrate is a direct rival.** |

Three leads were killed: the Companies House/CIC deadline watchdog (closed category — five rivals
plus AccountingWEB's own Excel how-to), the Buildium API-based SaaS (priced out), and the
willingness-to-pay exact-phrase method (zero forum voice).

---

## Top 10 backlog snapshot

| Rank | ID | Idea | Comp | Status |
|------|----|------|------|--------|
| 1 | 030 | ERS duty detector + 6 July nil-return watchdog | **13** | Deep-Dived (this run) |
| 2 | 029 | Correct-PAPDIS pension contribution file builder | **13** | Strengthened, Deep-Dived |
| 3 | 025 | Leave-liability provision report (Xero Payroll) | **13** | Strengthened, Deep-Dived |
| 4 | 017 | Customer-specific price lists bridge (QBO + Xero) | **13** | Deep-Dived ×2 |
| 5 | 027 | CIS300 pre-filing checker + nil-return watchdog | **12** | Deep-Dived |
| 6 | 006 | Click-to-cancel cancel-flow monitoring + archive | **12** | Deep-Dived ×2 |
| 7 | 028 | AE re-declaration watchdog | **11** | Re-scored down — do not build |
| 8 | 031 | UK ATED relief-declaration watchdog | **11** | New |
| 9 | 032 | PM-software ledger export extension | **11** | New |
| 10 | 026 | PLSL scheme return generator (AU) | **11** | Stale |

ID 012 retired this run. No new Stale marks were due: ID 028 turns three weeks old in run 23, and
ID 027 is three weeks old but sits at 12.

---

## Risks and watch-outs

- **A deep dive was reversed one week after publication.** ID 028's gap was closed by rivals that
  existed the whole time; the error was searching the big suites by name and never querying the duty
  name plus *"software"*. **New standing rule: query the duty directly before scoring whitespace.**
- **The binding constraint has not moved in 21 runs: nothing found says anyone would pay.** Run 21
  attacked it directly with willingness-to-pay phrasing and got zero forum voice. Penalty evidence
  and tribunal judgments prove a regime bites; they never prove a buyer.
- **Generic filing-deadline tracking is now a closed category.** Five live rivals plus a free tool
  and a published spreadsheet method. Only duties the existing engines demonstrably do not carry are
  worth a row — the test that killed 028 and capped 031.
- **The brief's preferred categories got their first row in six runs, with bad revenue news.** The
  only founder-reported browser-extension figures found were $60 MRR at 20,000 users, $22/month, and
  $36 MRR after two years — so such rows should carry Monetization 2 absent a real price anchor.
- **Concentration risk persists:** every row at 12+ remains UK/AU accounting compliance.
- **Access:** WebFetch has been blocked for three runs. Mode B still produced scorable output, but
  every price and quote here is a search-result snippet, not a page read.

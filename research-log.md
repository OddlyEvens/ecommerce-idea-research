# Research Log

Narrative notes per week: sources and angles tried, honest read on signal quality,
and guidance for the next run.

---

## 2026-07-31 — Week 1

### Source types and categories attempted

Planned emphasis for a week-1 baseline: broad sweep across primary-complaint sources
(Reddit / HN / Indie Hackers), 1-2 star review mining (Chrome Web Store, G2, Capterra,
Shopify app store), and marketplace willingness-to-pay signals (Acquire.com, Flippa).

Categories probed: Etsy/Shopify seller operations, short-term-rental host tooling,
freelancer invoicing and payment chasing, nonprofit/church volunteer scheduling,
cleaning/field-service crew scheduling, small food-producer production planning,
and Make/Zapier long-tail automation gaps.

### Honest read on signal quality: **unusable this week**

This run failed to produce a single idea meeting the evidence bar, and the cause was
tooling access, not a shortage of opportunity. Documented precisely so future runs
don't repeat the same dead ends:

1. **WebFetch is fully blocked in this environment.** Every host returned `HTTP 403
   Forbidden` at the tool layer — including `example.com` and `wikipedia.org`, which
   rules out a site-level block or a bot-detection issue. Also 403'd:
   `news.ycombinator.com`, `community.etsy.com`, `apps.shopify.com`, `g2.com`,
   `blog.acquire.com`, `producthunt.com`.
2. **Reddit is explicitly off-limits to the crawler.** `WebSearch` with
   `allowed_domains: ["reddit.com"]` returns a hard API error: *"The following domains
   are not accessible to our user agent: ['reddit.com']."* Reddit content also does not
   appear organically in results, even with `site:reddit.com` in the query string.
3. **Direct HTTP is blocked by egress policy.** `curl` to `hn.algolia.com` and
   `www.reddit.com` both failed with `CONNECT tunnel failed, response 403`, confirmed
   against the agent proxy status endpoint (`kind: connect_rejected`). Per the proxy
   README, policy denials must be reported, not routed around — so no workaround was
   attempted.
4. **That leaves WebSearch alone**, which returns page titles, URLs, and an AI-written
   summary of pages I cannot open and cannot verify. The routine's own brief names this
   exact artifact as insufficient: *"A single generic search result summary is NOT
   sufficient evidence."*

Compounding the access problem, WebSearch result sets for "user complains about X"
queries were dominated by SEO listicles ("7 Best cleaning business software tools in
2026"), vendor marketing pages, and Gumroad template spam. Queries aimed at 1-star
review text returned product *landing* pages, never review text. The search tool itself
repeatedly volunteered that it could not find the requested primary discussions.

Rather than pad the backlog with plausible-sounding ideas backed by unverifiable
summaries, this week reports zero — per the brief's explicit instruction to report
fewer honestly. A fabricated evidence trail would poison the persistent backlog for
every subsequent week, which is a far worse outcome than an empty week 1.

### What *was* established (market-level context only — NOT per-idea demand evidence)

These are real, linkable, and useful as background, but none validates a specific idea:

- Acquire.com's biannual multiples report (Jan 2026) puts the median SaaS sale at a
  **3.9x profit multiple** across 2024 and 2025 —
  https://blog.acquire.com/acquire-com-biannual-acquisition-multiples-report-jan-2026/
- Live Flippa listings show real small-SaaS businesses transacting at this scale:
  an AI SaaS at **$1.9K MRR, 74% gross margin, 230+ Stripe-verified subscribers**
  (https://flippa.com/11936046), and an e-commerce product-research SaaS at **$3K MRR**
  (https://flippa.com/12021962). Useful as a general willingness-to-pay floor.
- Indie Hackers solo-founder traction posts exist and are indexed (Zigpoll at ~$125K MRR
  solo; Habit Pixel $0 to $1K MRR in eight months) — these are *reachable by search but
  not readable*, so they remain unusable as quoted evidence.

### Guidance for next week

**Blocking issue to resolve first — this is the whole ballgame.** Nothing about the
research method needs changing; the access does. Ask the environment owner to either
enable WebFetch, or extend the egress allowlist to `reddit.com`, `news.ycombinator.com`,
`hn.algolia.com`, `www.indiehackers.com`, `chromewebstore.google.com`, `g2.com`,
`capterra.com`, `producthunt.com`, `apps.shopify.com`, and `app.acquire.com`.
Until one of those lands, every weekly run will terminate here for the same reason and
burn a scheduled slot for nothing.

**If access is restored**, start from the four parked leads in `idea-backlog.md` rather
than a cold sweep — the Etsy bulk-edit and cottage-food-production leads are the two
worth attacking first, and both need a competitive teardown before scoring (Etsy tooling
in particular smells crowded, and should probably score 1-2 on whitespace).

**If access is NOT restored**, do not re-run the same sweep — it is now known to be a
dead end. Better fallback uses of the slot, in priority order:
1. Mine *marketplace listings* (Flippa/Acquire listing titles surface real MRR figures
   directly in search results, without needing to open the page) to reverse-engineer
   which micro-SaaS categories are actually transacting.
2. ~~Mine public GitHub issue trackers via the GitHub MCP tools.~~ **Ruled out — do not
   attempt.** The GitHub MCP tools are present and unaffected by the WebFetch block, but
   this session's repository scope is restricted to `oddlyevens/ecommerce-idea-research`,
   and the scope rules explicitly prohibit using search tools that don't take a repo
   argument (such as `search_issues`) to reach outside it. Public-repo issue mining would
   require the environment owner to widen repository scope first. Noting this here so a
   future run doesn't rediscover it and waste the slot.

**Angles now considered saturated / low-yield — deprioritize:** generic "best X software
2026" queries (pure SEO farm), Shopify order-export tooling (many incumbents), and
freelancer invoice-chasing (crowded, and searches returned only vendor blogs).

---

## 2026-07-31 — Week 2 (Run 2, same calendar day as week 1)

**Note on filing:** the scheduler fired twice on 2026-07-31. Week 1's report
(`product-ideas-2026-07-31.md`) documents a zero-result run and was **not** overwritten;
this run is filed as `product-ideas-2026-07-31-run2.md`.

### Evidence mode: **B** (WebFetch UNAVAILABLE — second consecutive run)

STEP 0 control fetches were run fresh, not assumed from last week:

- `https://example.com` → **HTTP 403 Forbidden**
- `https://en.wikipedia.org/wiki/Main_Page` → **HTTP 403 Forbidden**

Both trivial hosts failing rules out site-level bot detection; this is the same
environment-level egress block week 1 documented. **The block now looks persistent rather
than intermittent.** Per the brief, WebFetch was not retried after the STEP 0 check and no
curl/direct-HTTP workaround was attempted.

### What worked this run — the method change that unblocked it

Week 1 concluded WebSearch alone was unusable. That was too pessimistic, and the fix was
narrow: **WebSearch returns result *titles* verbatim, and titles can themselves carry hard
evidence.** The AI-written summary is the untrustworthy part, not the whole output. Query
patterns that made titles do the work:

1. **Competitor + price in the query** → titles come back containing real list prices.
   Best single hit of the run: `"Profound Alternatives: 5 AI Visibility Tools That Don't
   Cost $499/Month"` — a competitor name, a real price, and a positioning complaint, all in
   a verbatim title.
2. **Marketplace listing mining** (week 1's own suggestion — it worked). Flippa listing
   titles embed real metrics: `"$44K rev, $8.5K profit in 10 mos, $3.9K MRR, 77 subs,
   5.0-star Chrome extension"`. Numbers straight from the title, no page open needed.
3. **Forum-thread-title targeting.** Searching the *shape of a thread title* rather than the
   topic surfaced e.g. Soapmaking Forum's "Inventory and batch tracking software" and the
   AppleVis thread "Website widget overlays (accessiBe, Userway, etc) are not accesible."
4. **Regulatory forcing functions** turned out to be the richest vein by far — real dates,
   real fines, real enforcement actions, all indexed and quotable without opening a page.
   This is what produced ID 001 (composite 16), the only strong idea in two runs.

### What did NOT work

- Generic "I wish there was an app that" / "is there a tool that" exact-phrase queries →
  still pure SEO listicle farm (`bigideasdb.com`, `appnatively.com`, "40 App Ideas Backed by
  1M+ Complaints"). Week 1 said this; confirmed again. **Stop using these.**
- `site:` operators and Reddit remain unavailable — Reddit is hard-blocked to the user agent.
- Chrome Web Store 1-star review text is not reachable by search; queries return platform
  docs and Google Groups threads about the review system being broken, never review text.
- Asking for HN *comment* content returns only the submission title. Comments need Mode A.

### Honest read on signal quality: **usable but soft**

Four ideas cleared the Mode B bar, versus zero last week — a real improvement, and the method
above is the reason. But calibrate down: no page was read in full, and one direct conflict
went unresolved (Craftybase entry price reported as both $20/mo and $49/mo Studio by
different sources). Where sources conflicted I recorded the conflict rather than picking.

Three of the four new ideas score poorly on whitespace (1–2). That is not padding — those
rows exist so week 3 does not re-research crowded ground. The genuine finding is ID 001, and
it came from asking "where does regulation force a purchase?" rather than "what are people
complaining about?"

**Negative findings recorded deliberately** (each one saves a future slot):
- PCI DSS 6.4.3/11.6.1 → killed by a 2025 SAQ A change; obligation no longer reaches small
  merchants. Ruled out.
- Etsy bulk-edit → crowded (Evlista, eRank, Sale Samurai, Alura). Retired.
- Maker inventory → crowded (Craftybase, Inventora, SoapMaker 3, plus free open-source
  Craftplan). Recorded but capped at whitespace 2.

### Guidance for next week

1. **If WebFetch is restored, drop everything and fetch
   [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237)
   first** — "Ask HN: What do you still do manually in 2026 that should be automated?" Its
   stated criteria (5+ times a week, looked for a tool and nothing good exists, would pay
   $10–20/month) match this project's brief almost exactly. Hundreds of self-qualified demand
   statements on one page. This is the single highest-value target identified in two runs.
   Second priority under Mode A: re-validate ID 001 by opening the FTC order PDF and the
   TestParty lawsuit research directly.
2. **If still Mode B, lead with regulatory forcing functions** — the vein that actually
   produced this week's only strong idea. Untried candidates: EU Digital Product Passport
   (textiles/batteries, 2027 — check whether prep demand exists *now*), state-level US privacy
   laws hitting small e-commerce, EU packaging waste regulation, and the EAA's national
   implementations diverging by member state. Pair each with a price-anchored competitor query
   to force list prices into result titles.
3. **Also still Mode B: keep mining marketplace listing titles** (Flippa, Acquire) — verbatim
   MRR figures with no page access required. Useful for reverse-engineering which micro-SaaS
   categories actually transact.
4. **Escalation, unchanged from week 1 and now more warranted:** two consecutive runs blocked.
   Ask the environment owner to enable WebFetch or extend the egress allowlist to at least
   `news.ycombinator.com`, `hn.algolia.com`, `reddit.com`, `chromewebstore.google.com`,
   `apps.shopify.com`, `g2.com`, `capterra.com`, and `producthunt.com`. Mode B works, but it
   yields provisional evidence and caps confidence on every score in the backlog.
5. **Do not re-research:** generic wish-phrase queries, Etsy seller tooling, maker/craft
   inventory, AI-visibility tracking, PCI DSS client-side scripts, freelancer invoice chasing,
   Shopify order export, "best X software 2026" queries.

---

## 2026-08-03 — Week 3

### Evidence mode: **B** (WebFetch UNAVAILABLE — third consecutive run)

STEP 0 control fetches re-run fresh, not assumed:

- `https://example.com` → **HTTP 403 Forbidden**
- `https://en.wikipedia.org/wiki/Main_Page` → **HTTP 403 Forbidden**

Identical to weeks 1 and 2. Three consecutive runs, both trivial control hosts failing, no variation:
**the block is persistent, not intermittent.** Per the brief, WebFetch was not retried after STEP 0 and
no curl/direct-HTTP workaround was attempted.

### The methodological breakthrough this week — Shopify App Store review text is searchable

Week 2 concluded that 1-star review text was unreachable. That conclusion was **correct for the Chrome
Web Store and wrong as a generalisation**. `apps.shopify.com/<app>/reviews` pages are indexed and their
verbatim review text comes back in search-result text. This is the first channel in three runs that
yields *actual user complaints with dollar figures*, not law-firm summaries.

Query shape that works:

```
apps.shopify.com reviews <category> "<complaint phrase>" merchant 1 star
```

It produced, verbatim: *"it became so expensive that it put the app out of the question for us"* and
*"Held hostage on a 12 month contract… was paying about $300/month and they jacked it up over
$600/month."* That is exactly the evidence class the brief asks for, obtained under Mode B.

**Second new channel: `community.shopify.com` threads are indexed, titles *and* partial reply content.**
Search surfaced not just the thread title but merchants' actual answers ("reordering stock before it runs
out, reconciling inventory across locations, chasing suppliers for POs"). Four high-value threads are now
parked in `idea-backlog.md`. This partially defeats the week-2 finding that forum *comments* need Mode A —
Shopify's forum is more indexable than HN's.

### What did NOT work (each of these saves a future slot)

- **Acquire.com listing mining** — unlike Flippa, returns only SEO listicles and Acquire's own marketing
  pages, never listing titles with metrics. **Flippa listing mining still works** (a `$44K rev, $8.5K
  profit, $3.9K MRR, 77 subs` title came back again). Use Flippa, skip Acquire.
- **G2 / Capterra review text** — still unreachable. Queries return platform-comparison content about G2
  and Capterra themselves. The search tool explicitly said the reviews "require searching within the
  review platforms themselves." Confirmed twice now; **stop trying**.
- **Generic price-hike backlash queries** — surfaced real numbers (QuickBooks +25% in 2026, Plus $85→$99,
  Desktop Pro Plus $1,149/yr) but only for categories far too large to build against. Low yield for a
  solo builder; the wedge is always "replace an accounting suite."
- Attempts to surface the `/t/577348` "$100/month problem" thread's replies failed — only the title and
  the opening post came back. Title-shaped queries get the thread; content-word queries get the replies.
  Use content words.

### Honest read on signal quality: **best channels yet, weakest ideas yet**

A genuine tension this week. The evidence *channels* improved materially (real merchant quotes for the
first time), but the ideas those channels produced scored **11–13** — worse than week 2's ID 001 at 16.
That is not a failure of method; it is what the evidence said, and it is recorded rather than inflated.

Two structural findings worth carrying forward:

1. **The regulatory vein has a hard ceiling of Demand 3.** It reliably produces deadlines, fines and price
   anchors — and it produced the backlog's only 16 — but it never produces a person saying they want to
   buy something. IDs 002, 006 and 007 are all capped at 3 for this reason, consistently.
2. **Obvious price chasms are already arbitraged.** ID 004 (AI visibility) and now ID 009 (inventory
   forecasting) followed the identical arc: a loud, verifiable "too expensive" complaint, and a $10–49/mo
   competitor already sitting in the gap by the time it was found. **New rule for week 4: check the cheap
   tier before scoring demand, not after.** A "too expensive" complaint is a lagging indicator.

Also recorded: the ID 008 kill. Merchant fury about Shopify app costs is loud and quotable, but **only
1.8% of stores spend over $100/mo on apps** — the complaints are real and the paying pool is thin. Finding
the datum that kills an idea is the week's second-most useful output.

### Guidance for next week

1. **If WebFetch is restored, the target order is unchanged at the top:**
   [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237) first, then the
   four `community.shopify.com` threads now parked in the backlog, then re-validate ID 001 (FTC/accessiBe
   order) and ID 006 (ProsperStack pricing page, state ARL texts) under Mode A.
2. **If still Mode B, lead with marketplace review mining — it is now the highest-yield channel.** Extend
   the `apps.shopify.com reviews "<phrase>"` pattern to other indexed marketplaces not yet tested:
   WordPress.org plugin reviews, Atlassian Marketplace, Zapier app reviews, Notion template marketplaces,
   Squarespace/Wix extensions. Prioritise categories with **few** competing apps — this week's failures
   (wholesale, returns, forecasting) all had 9+ incumbents visible on a single results page.
3. **Pair every review-mined complaint with an immediate cheap-tier check** before writing it up. Two of
   four ideas this week died at that step, and both deaths were only discovered after the demand work.
4. **Regulatory vein — remaining untried:** state-level ARL expansion beyond CA/NY/MN/VA, NY algorithmic
   pricing disclosure, FTC junk-fee rule for lodging/ticketing. Expect Demand 3 ceilings; only pursue if
   paired with a real price chasm as ID 001 was.
5. **Escalation, third consecutive run.** Mode B is now genuinely productive — this run disproved two of
   week 2's "unreachable" verdicts — so the block is no longer fatal. But no page has been read in three
   runs and every score carries that caveat. Enabling WebFetch, or allowlisting
   `news.ycombinator.com`, `hn.algolia.com`, `reddit.com`, `community.shopify.com`, `apps.shopify.com`,
   `g2.com`, `capterra.com` and `producthunt.com`, would raise confidence across the entire backlog.
6. **Do not re-research** (additions this week): local-food/farm ordering, cookie/GPC scanners, Shopify
   B2B wholesale, Shopify inventory forecasting, Shopify app-spend auditing, EU PPWR, EU DPP, and
   Acquire.com listing mining — plus everything on week 2's list.

---

## 2026-08-10 — Week 4

### Evidence mode: **B** (WebFetch UNAVAILABLE — fourth consecutive run)

STEP 0 control fetches re-run fresh, not assumed:

- `https://example.com` → **`EGRESS_BLOCKED`** — "Access to example.com is blocked by the network egress proxy."
- `https://en.wikipedia.org/wiki/Main_Page` → **`EGRESS_BLOCKED`** — same message.

**The error shape changed this week and it is diagnostically useful.** Weeks 1–3 all reported a bare
`HTTP 403 Forbidden`; this run returns a structured `{"error_type":"EGRESS_BLOCKED","domain":...}`
envelope naming the egress proxy explicitly. Same outcome, but it settles the open question from week 1:
this is a **deliberate egress allowlist**, not bot detection, not a site-level block, and not a transient
fault. Four runs, zero variation. Per the brief, WebFetch was not retried after STEP 0 and no
curl/direct-HTTP workaround was attempted.

### Channels tested this week — two new, one confirmed, four dead

**NEW and working: `wordpress.org/support/topic/` review titles are indexed verbatim.** WordPress.org
files plugin reviews as support topics, and the title comes back in full, e.g. *"I wish we'd never
started using WooCommerce"*, *"Extremely Poor Support, Beware — [Wholesale Suite]"*, *"Buyer Beware —
Support Now Gone for 12 Days — WTF? — [WP Compress]"*, *"Don't buy this plugin and don't fall for the
fake reviews — [Eventin]"*. Best hit of the run went further and surfaced **specific removed features**:
*"WAIT BEFORE 'UPGRADING'! [REVISED] — [WooCommerce Shipping]"* naming the lost box-packing algorithm,
label re-purchasing, and address auto-validation.

**But calibrate the channel down.** It yields *quality* complaints — poor support, bugs, fake reviews —
far more than *gap* complaints, and with roughly 60,000 plugins WordPress almost never has a hole. Every
lead it produced this week died at the cheap-tier check (box packing → Octolize; salon booking → the
1-star reviewer *names Amelia as the working alternative* in the review itself). Treat it as a
secondary channel behind the Shopify App Store, not a replacement.

**Confirmed still working:** Flippa listing-title mining (refreshed multiples: micro-SaaS <$1M ARR at
**2.85× annual profit** average, **6.13×** top quartile; Chrome extensions **24–40× monthly revenue**;
freemium extensions at $500–2K MRR selling for $15–60K; Flippa SaaS transactions **+73.5% in 2025**),
and `community.shopify.com` thread + partial-reply indexing.

**Dead — stop trying (each confirmed this run):**
- **Trustpilot review text** — aggregator/SEO pages (softwareadvice, G2, Capterra, GetApp) intercept
  every query. Same failure mode as G2/Capterra in week 3.
- **iOS / Google Play review text** — not indexed. Queries return ASO-industry blog posts about review
  management. This closes out the last unexplored item on the brief's suggested source list.
- **Atlassian Marketplace** — returns Atlassian's own developer docs and marketplace-policy pages.
- **Notion template marketplace** — returns Notion's help-centre refund policy and Gumroad spam.

### Honest read on signal quality: **narrow but the best single idea since week 2**

Two ideas cleared the bar against a 4–6 target. Reported as two. The compensation is that one of them,
**ID 010 (Prop 65, composite 14)**, is the second-strongest row in the backlog and the first regulatory
idea in four weeks to **break the Demand-3 ceiling** that week 3 identified as structural. The reason it
broke is worth recording as a rule:

> **The regulatory vein produces Demand 4+ only when the enforcement mechanism is a private bounty,
> not a state agency.** Agency enforcement produces law-firm advisories and nobody complaining. Prop 65's
> ~40 private enforcers filing ~3 notices a day produce *victims who post on seller forums* — which is
> exactly the primary-source evidence class the brief asks for. Look for other private-right-of-action /
> bounty statutes: that is where regulation and real complaints overlap.

**Five kills this week**, all at the pre-scoring cheap-tier check — the rule week 3 introduced, now
clearly earning its place, since four of the five would otherwise have consumed full write-ups:
WooCommerce box packing (Octolize), EU Omnibus 30-day pricing (five-plus apps at $14.90–14.99/mo), FDA
nutrition labels (KitchenSync $14.99, Food Label Maker $49), EU GPSR (seven-plus vendors, and the core
deliverable is a legal service not software), HTS/tariff codes (Tariff HS Code Compliance already ships
the exact described feature).

**Also recorded honestly:** ID 011 (supplier PO chasing) graduated from parked lead to a scored row of
13, but as a *negative* finding — three independent Shopify threads confirm the pain, and Auto Purchase
Orders at $24.99/mo plus Replenishly at $299/yr already occupy the tier. This is the **fourth** instance
of the arc "loud verifiable complaint → gap already filled" (004, 009, 011, and box packing). The
pattern is now strong enough to state as a prior: *if a complaint is discoverable by searching "X is too
expensive", the arbitrage has already happened, because every other builder runs that same query.*

**Staleness check:** no row qualifies yet. The oldest ideas date to 2026-07-31, ten days ago, so nothing
has reached the 3-week threshold. ID 005 (composite 10) is the first candidate and is already retired.

### Guidance for next week

1. **If WebFetch is restored, target order is unchanged and now four weeks old:**
   [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237) first, then the
   four `community.shopify.com` threads, then re-validate under Mode A in composite order — ID 001
   (FTC/accessiBe order), then **ID 010** (the OEHHA Article 6 regulation text and the CA AG's 60-day
   notice register at [oag.ca.gov/prop65](https://oag.ca.gov/prop65), which would convert ID 010's
   demand evidence from forum titles to primary records and plausibly move it to 5).
2. **If still Mode B, hunt private-right-of-action statutes** — the rule derived above is the most
   actionable finding of this run. Untried candidates with bounty or private-suit mechanics: ADA website
   suits by state (feeds ID 001), TCPA/telemarketing consent, BIPA-style biometric laws beyond Illinois,
   state wiretap claims against session-replay and chat widgets (an active plaintiff industry against
   e-commerce sites, and *directly* adjacent to ID 001's scan-and-fix shape), and FDCPA-style consumer
   statutes. Pair each with a cheap-tier check *before* any demand work.
3. **Do not spend another slot on:** Trustpilot, iOS/Android app-store reviews, Atlassian Marketplace,
   Notion Marketplace, Acquire.com, G2/Capterra, generic wish-phrase queries. The brief's suggested
   source list is now fully explored under Mode B; Reddit, HN comments, Chrome Web Store and Product Hunt
   comments require Mode A and nothing else remains untested.
4. **Do not re-research** (additions this week): WooCommerce box packing and WooCommerce shipping
   generally, EU Omnibus price history, FDA nutrition labels, EU GPSR, HTS/tariff codes, supplier PO
   tooling — plus everything on weeks 2 and 3 lists.
5. **Escalation, fourth consecutive run.** Mode B is genuinely productive and produced a 14 this week, so
   the block is not fatal — but the brief's own evidence bar (Mode A preferred, "do not rely on
   WebSearch's summary alone when WebFetch is available") cannot be met at all, and **no page has been
   read in four runs**. Every composite in the backlog carries that caveat. The single highest-leverage
   change available to this project remains allowlisting `news.ycombinator.com`, `hn.algolia.com`,
   `reddit.com`, `community.shopify.com`, `apps.shopify.com`, `wordpress.org`, `sellercentral.amazon.com`,
   `oag.ca.gov`, `g2.com` and `producthunt.com` for egress.

---

## 2026-08-17 — Week 5

### Evidence mode: **B** (WebFetch UNAVAILABLE — fifth consecutive run)

STEP 0 control fetches re-run fresh, not assumed:

- `https://example.com` → **`EGRESS_BLOCKED`** — "Access to example.com is blocked by the network egress proxy."
- `https://en.wikipedia.org/wiki/Main_Page` → **`EGRESS_BLOCKED`** — same message.

Identical structured envelope to week 4, confirming week 4's diagnosis: a deliberate egress
allowlist, not bot detection, not transient. **Five runs, zero variation.** Per the brief,
WebFetch was not retried after STEP 0 and no curl/direct-HTTP workaround was attempted.

### The finding of the run is a channel, not an idea

**NEW and working: `support.google.com/business` community threads are indexed verbatim —
titles *and* partial reply content.** One query returned seven distinct threads carrying the
complaint in the title itself (*"Google My Business Profile Disappeared, 200+ Reviews lost"*,
*"Reviews disappeared after reinstatement – locked duplicate thread prevents follow-up"*,
*"Listing Was Suspended + Reinstated. Lost visibility, and thousands of reviews are missing"*).

**NEW and working: `localsearchforum.com`.** A vBulletin/XenForo-style local-SEO forum, deeply
indexed, and unusually good at surfacing *practitioner* detail rather than owner venting —
result text carried an agency reporting four client listings "losing 3 reviews every day,"
which is exactly the evidence class the brief asks for.

Together these open the **local-business** category, which four prior weeks of e-commerce and
Shopify work never touched. Treat this pair the way week 3 treated the Shopify App Store: the
lead channel for week 6, not a one-off.

### What did NOT work (each saves a future slot)

- **`community.intuit.com` / QuickBooks** — returned Intuit's own marketing and help-centre
  pages, never forum threads. Query shape may be salvageable but one attempt was low-yield.
- **`community.etsy.com`** — threads *are* indexed and reply content came back, but the vein is
  wrong: "how many hours do you spend" threads yield time-spent laments, not tool gaps. Etsy
  remains a dead category for this project.
- **Show HN "I built it because no tool existed"** — five query rewrites, and the search tool
  itself gave up. It re-surfaced Craftplan (already ID 003) and nothing new. **Stop.**
- **`sellercentral.amazon.com` with content-word queries** — the thread-title shape that found
  Prop 65 works; "anyone else / how do you keep track of" phrasing returns the forum homepage
  and FAQ. Use title shapes on this domain, not content words.
- **`wordpress.org` removed-feature queries** — the week-4 channel did not reproduce this week;
  queries drifted to developer changelogs. The channel is real but the query needs a plugin
  *name* in it.

### Honest read on signal quality: **one real idea, five kills, one good channel**

Two rows added against a 4–6 target, and only one of them (ID 012, composite 13) is a build
candidate; ID 013 (CIPA, 11) is filed as a negative finding. Reported as two rather than padded.

**Five kills at the pre-scoring cheap-tier check** — CIPA scanners (PieEye $10–14, CookieScript
€8–19, Termly $10, free scanner at ciparisk.com), FTC fake-review rule, GBP reinstatement
(Fiverr gigs $25–105), TCPA/SMS consent (built into Klaviyo/Postscript/Attentive), and Shopify
payout reconciliation (CONA/A2X — closing a lead carried since week 1).

Two structural findings worth carrying:

1. **Week 4's private-bounty rule needs a second clause.** CIPA is a textbook private bounty —
   $5,000 per violation, serial litigants, small businesses explicitly targeted — and it still
   produced nothing, because the *tooling* had already been commoditised by the consent-management
   industry. Revised rule: **private bounty gets you demand; you still need a compliance surface
   that no existing category already owns.** Prop 65 (ID 010) cleared both. CIPA cleared only the
   first, and is really the week-3 cookie/GPC kill wearing a new label.
2. **A new kill shape: when the deliverable is a human service, there is no product.** GBP
   reinstatement joins EU GPSR in this bucket. Cheap Fiverr labour is a competitive tier and
   should be checked like any software tier.

Also worth stating plainly: ID 012 is the **fifth** instance of "loud verifiable complaint → gap
already filled" (004, 009, 011, box packing, now 012). What makes 012 survivable where the others
did not is that the remaining gap sits **behind a non-obvious barrier** — Google's manual API
approval, quota 0 until granted — rather than behind a price point any builder can undercut. That
is now the most useful screen this project has: *look for gaps guarded by a gate, not by a price.*

**Staleness check:** still nothing qualifies. The oldest rows date to 2026-07-31, 17 days back —
just under the 3-week threshold. **Next week (2026-08-24) IDs 002, 003, 004, 005 and 008 all cross
it**, and 004 (11), 005 (10) and 008 (11) sit below composite 12, so expect the first Stale marks
of the project. ID 005 is already retired.

### Guidance for next week

1. **If WebFetch is restored, target order (now five weeks old at the top):**
   [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237) first,
   then the four `community.shopify.com` threads, then re-validate ID 001 and ID 010 under Mode A.
   **New Mode-A priority inserted at position 3:** open the `localsearchforum.com` thread
   [Missing Reviews/ Reviews Disappearing](https://localsearchforum.com/threads/missing-reviews-reviews-disappearing.59057/)
   — five-plus pages of practitioner detail that would move ID 012's demand evidence from titles
   to quotes, and would settle whether anyone in that thread names a tool they already pay for.
2. **If still Mode B, lead with the local-business pair** (`support.google.com/business` +
   `localsearchforum.com`). Untried local verticals with the same shape: Google Ads account
   suspensions for small advertisers, Apple Business Connect, Bing Places, and the multi-location
   franchise reporting workflow. Apply the revised screen — prefer gaps guarded by an approval
   gate or a data-access barrier over gaps guarded only by price.
3. **Before any ID 012 build work, the go/no-go is the Google API access request**, not code.
   Quota is 0 until manual approval; requests are reportedly denied where a project does not
   consistently hit its QPM limit. Verify this under Mode A if access returns.
4. **Do not re-research** (additions this week): CIPA and website-tracking wiretap scanners, the
   FTC fake-review rule, GBP suspension/reinstatement, TCPA/SMS consent tooling, Shopify payout
   reconciliation, Etsy community mining, and Show HN motivation queries — plus everything on the
   weeks 2, 3 and 4 lists.
5. **Escalation, fifth consecutive run.** Mode B keeps producing — a new category and two new
   channels this week — so the block is not fatal. But the brief's preferred bar has now been
   unmeetable for five straight runs and no page has ever been read. Allowlisting
   `news.ycombinator.com`, `hn.algolia.com`, `reddit.com`, `localsearchforum.com`,
   `support.google.com`, `community.shopify.com`, `apps.shopify.com`, `wordpress.org`,
   `sellercentral.amazon.com` and `producthunt.com` remains the single highest-leverage change
   available to this project.

---

## 2026-08-24 — Week 6

### Evidence mode: **B** (WebFetch UNAVAILABLE — sixth consecutive run)

STEP 0 control fetches re-run fresh, not assumed:

- `https://example.com` → **`EGRESS_BLOCKED`** — "Access to example.com is blocked by the network egress proxy."
- `https://en.wikipedia.org/wiki/Main_Page` → **`EGRESS_BLOCKED`** — same message.

Identical structured envelope to weeks 4 and 5. **Six runs, zero variation.** Per the brief, WebFetch
was not retried after STEP 0 and no curl/direct-HTTP workaround was attempted.

### Honest read on signal quality: the weakest idea week of the project

Three rows added against a 4–6 target, and **all three lean negative** (composites 11–12). Not one is
a build recommendation. Reported as three rather than padded. The compensating output is
infrastructural: one new channel, one new evidence class, one parked lead closed, and six kills.

### Channels tested — one new and working, one new but gated, several dead

**NEW and working: `contractortalk.com`.** A deeply-indexed XenForo construction forum, and the first
channel to open the **construction / home-services vertical** that six weeks of e-commerce, Shopify and
local-SEO work never touched. Title queries return the thread plus genuinely useful result text — the
COI thread surfaced a specific failure (a sub's supervisor RRP certs expired because *"the company
renewed but the supervisors didn't take renewal courses"*) and a specific feature request (flag
expiring dates; track X-Mod, OSHA 300A, incident rates). Same query discipline as
`sellercentral.amazon.com`: **title shapes work, content-word shapes ("I built my own", "nothing out
there") return nothing.** Sister forums `hvac-talk.com` and `plumbingzone.com` are indexed but thinner
— they returned software-recommendation threads, not gap complaints.

**NEW but gated: public feature-request boards.** `ideas.gohighlevel.com` individual request pages are
indexed, and Canny-hosted boards exist at `feedback.*` subdomains. This is potentially the **best
evidence class this project could reach** — a request marked *declined / not planned* on a paid
product's own board is documented unmet demand from paying customers, which is strictly better than a
forum complaint. But **the status label and vote count are the entire signal, and neither survives into
search results.** Parked in the backlog as a Mode-A-only lead. This is now the second high-value target
(after the Ask HN thread) that Mode B can see the door of but not open.

**Confirmed but shallower than hoped: `community.shopify.com`.** A new companion thread surfaced —
[/t/662111](https://community.shopify.com/t/whats-one-shopify-task-you-still-manage-manually-or-in-a-spreadsheet/662111)
— but content-word mining of it returned only the three tasks already resolved into IDs 009 and 011,
plus generic product-CSV uploading. The indexed reply fragments on these threads appear to be shallow;
week 3's optimism about mining them under Mode B should be calibrated down.

**Dead this run:** `site:reddit.com` exact-phrase wish queries (returned Gumroad spam — consistent with
weeks 2–5, **stop trying entirely**); `biggerpockets.com` (forum topics *are* indexed and the vertical
is real, but every query landed on spreadsheet-template threads and the tool tier is crowded —
Stessa, RentRedi, TenantCloud, Innago, Avail, DoorLoop, Rentec named in one snippet); `dentaltown.com`
(site-scoped queries never returned the domain — vendor content intercepts, same failure mode as
Trustpilot); `community.zapier.com` (one weak thread; the week-1 connector-gap lead stays untouched
and should probably be retired).

### Six kills at the pre-scoring cheap-tier check

TTB COLA pre-check (**COLAClear and COLA Cloud already occupy the exact niche**, and the urgency
premise failed — 7-day median processing in Aug 2026); MoCRA cosmetics (under-$1M exemption plus soap
excluded entirely — the covered population is gutted from both ends); STR permit renewal (zero host
complaints; sources recommend *calendar reminders*, and you cannot sell against a calendar entry);
Medicare call-recording retention (telephony + multi-year audio storage is the "heavy infrastructure"
the brief excludes); LSA lead disputes (**premise expired** — Google deprecated manual disputes in
mid-2024 and auto-credits now); and the Google/LSA agency suspension vein (single-domain, and it lands
on week 5's service-not-software kill).

### Structural findings worth carrying

1. **A new kill shape: the expired premise.** LSA lead disputes and, partly, TTB COLA both died
   because the pain the product would address *used to* exist and no longer does. Mode B search results
   skew toward older indexed content, so this failure mode is systematically likelier here than in a
   Mode-A run. **Add a "does this pain still exist in 2026?" check alongside the cheap-tier check.**
2. **The vendor-SEO contamination problem is now material.** Two of this week's three rows lean on
   pricing from a competitor's own comparison page (`billyforinsurance.com` comparing itself to myCOI;
   `certifiedpayrollpro.com` comparing itself to eBacon and Points North). Under the Mode B rule a price
   in a snippet is legitimate signal, but these are marketing documents about rivals. Both rows carry
   the caveat explicitly. Treat any price quoted by a competitor as approximate.
3. **Sixth instance of "loud verifiable complaint → gap already filled"** (004, 009, 011, box packing,
   012, now 015). The week-4 prior is holding without exception. Week 5's refinement — *look for gaps
   guarded by a gate, not by a price* — was applied deliberately this week to four candidates
   (SP-API, LCPtracker/DIR portals, TTB COLAs Online, CMS retention). **The screen worked as a filter
   but produced no winner**, because in every case the gate that would have deterred competitors also
   deterred *this* builder: it showed up as feasibility 2–3, not as whitespace 4–5. Refined again:
   **a useful gate must be one a solo builder can pass but a competitor won't bother to** — a manual
   approval you can wait out (ID 012's) qualifies; a format-and-portal integration burden (ID 016) does
   not.

### Staleness

**First Stale marks of the project**, exactly as week 5 predicted: **IDs 004 (11), 005 (10) and 008
(11)** have passed three weeks below composite 12. IDs 002 (12) and 003 (13) also crossed three weeks
but sit at or above the threshold and stay active. ID 003 was deep-dived this run.

### Deep dive note

ID 003 was the highest non-deep-dived row (13, tied with 011). Both tied rows carry *do not build*
notes, so week 5's tie-break rule did not resolve cleanly; broken toward 003 because its note leaves
an explicit door open. **The deep dive returns a conditional-NO** and reduces the whole idea to one
unanswerable-under-Mode-B question: does Craftybase already ship lot→customer reverse traceability?
That question is now the first Mode-A item for ID 003.

### Guidance for next week

1. **If WebFetch is restored, target order (now six weeks old at the top):**
   [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237) first; then
   the **new position 2 — public feature-request boards filtered to declined/not-planned, sorted by
   votes**, which is a higher-yield evidence class than anything Mode B can reach; then the
   `localsearchforum.com` missing-reviews thread; then the Craftybase feature page (settles ID 003's
   go/no-go in one fetch); then re-validate IDs 001 and 010.
2. **If still Mode B, mine `contractortalk.com` properly with title shapes** — this week only scratched
   it, and it is the freshest working channel. Untried adjacent forums with the same structure worth one
   query each: `roofing.com`, `landscaperstalk`, `garagejournal` trade sections, `truckersreport.com`.
   Prefer the **office/admin** subforums over the trade subforums; that is where tool gaps live.
3. **Apply the refined gate screen**: a gate is only an advantage if a solo builder can pass it and a
   competitor would not bother. Waiting-out an approval qualifies. Portal-format integration does not.
4. **Add the expired-premise check** to the pre-scoring routine, alongside the cheap-tier check. Two
   kills this week came from pain that no longer exists.
5. **Do not re-research** (additions this week): TTB COLA / alcohol label approval, MoCRA and cosmetics
   registration, short-term-rental permits, Medicare/CMS call recording, LSA lead disputes, Amazon fee
   tooling, COI tracking, certified payroll, `reddit.com` exact-phrase wish queries, `dentaltown.com`,
   `biggerpockets.com` landlord tooling — plus everything on the weeks 2–5 lists.
6. **Escalation, sixth consecutive run.** Mode B is still producing channels, but it has now produced
   **three consecutive negative-leaning rows and no build candidate**, and the two highest-value targets
   this project has ever identified (the Ask HN thread, and now declined feature-request boards) are
   both Mode-A-only. The block has moved from "not fatal" to "the binding constraint on output
   quality." Allowlisting `news.ycombinator.com`, `hn.algolia.com`, `reddit.com`, `canny.io`,
   `ideas.gohighlevel.com`, `localsearchforum.com`, `support.google.com`, `community.shopify.com`,
   `apps.shopify.com`, `contractortalk.com`, `wordpress.org` and `sellercentral.amazon.com` remains the
   single highest-leverage change available.

---

## 2026-08-31 — Week 7

### Evidence mode: **B** (WebFetch UNAVAILABLE — seventh consecutive run)

STEP 0 control fetches re-run fresh, not assumed:

- `https://example.com` → **`EGRESS_BLOCKED`** — "Access to example.com is blocked by the network egress proxy."
- `https://en.wikipedia.org/wiki/Main_Page` → **`EGRESS_BLOCKED`** — same message.

Identical structured envelope to weeks 4–6. **Seven runs, zero variation.** WebFetch was not retried
after STEP 0; no curl or direct-HTTP workaround attempted.

### Honest read on signal quality: the best run since week 2, and the first with two build candidates

Three rows against a 4–6 target — reported as three, not padded — but the composition is different
from week 6's three negatives. **Two rows scored 15**, the highest new scores since week 2, and both
carry **Whitespace 4**, a rating that had not appeared in five weeks. One row (019) is a clean kill.
Eight kills total, two new working channels, and one correction to week 6's own guidance.

### The finding of the run: week 6's "Mode-A-only" verdict on feature-request boards was wrong

Week 6 identified public feature-request boards as potentially "the best evidence class this project
could reach" and then parked them, reasoning that **status labels and vote counts do not survive into
search results**. That is true for Canny-hosted boards and false for Lithium/Khoros-hosted vendor
communities:

- `community.hubspot.com` returned, **in result text**, a Dec 2019 request marked *"Not Currently
  Planned"* with **428 upvotes**; an Apr 2021 Sales Hub forecasting request, *"Not Currently
  Planned"*; a Mar 2022 workflow throttling request, same status; plus board-level totals (92 in
  development, 252 in beta, 2,121 delivered, 36 alternative solutions).
- `community.xero.com` returned status **and age**: a custom report builder marked **"Not Planned"**
  with Xero's stated reason (*"the effort required doesn't seem to be the best use of resources at
  the moment"*), a user complaining a feature was *"not planned after two years of your customers
  asking for it"*, and — the single most valuable datum of the run — a **tiered price-list request
  open since 2012**.
- `ideas.gohighlevel.com` (Canny) still returns only category pages: no status, no votes. Confirmed.
- `community.airtable.com` and `community.notion.so` surfaced no status vocabulary at all.

**Rule extracted: Lithium/Khoros vendor communities are a first-class Mode B channel; Canny boards
are not.** This channel produced ID 017 directly.

### Channels tested — two new and productive, several dead

**NEW and productive: `practicalmachinist.com`.** Deeply-indexed XenForo forum with a dedicated
**"Shop Management and Owner Issues"** subforum. Week 6's rule — *prefer the office/admin subforum
over the trade subforum* — held perfectly; essentially all signal came from that one subforum. Result
text carries verbatim complaints **with dates**, including a 2 July 2026 thread. Produced ID 018.

**NEW and productive: `signs101.com`.** Same structure, same discipline. Produced ID 019 (a kill) and
a hard price datum (shopVOX $215 → $366/mo) confirmed on a second domain (Capterra UK).

**NEW and working, category exhausted: `talk.newagtalk.com` (AgTalk).** Opens the agriculture
vertical. Title queries work well and return real threads. The record-keeping category itself is
closed (see kills), but the channel is worth keeping for other ag categories.

**Also indexed and usable, categories closed:** `lawnsite.com`, `thetruckersreport.com`,
`woodweb.com` (its Business and Management Forum is indexed and returned real threads —
worth a proper mining pass next week, it was only sampled).

**Dead this run:** `community.spiceworks.com` (site-scoped queries never returned the domain —
vendor/G2 interception, same failure mode as `dentaltown.com` and Trustpilot; also note
`itflow-org/itflow`, a free open-source MSP billing tool, would kill the cheap tier anyway);
`cnczone.com` and `eng-tips.com` (site-scoped queries returned nothing);
`community.airtable.com` / `community.notion.so` (no status vocabulary).

### Kills (8)

1. **QBO invoice feature-restoration** — the **expired-premise screen's first solo kill**, and it
   killed the shape this project rates most highly (feature *loss*). Complaints about lost subtotals
   and lost billable-time grouping are real, loud and verbatim — and date from the May 2024 new-invoice
   rollout. Intuit has since restored both natively (custom form styles group/subtotal by date or
   type; an explicit "Add subtotal" command; Group Time by Service). **Week 6 added this screen; it
   paid for itself in week 7.**
2. **Xero custom reporting** — cheap tier occupied and its floor is free: Syft entry $0, G-Accon
   $50/mo, Fathom from $50/mo.
3. **Farm record-keeping / grain contracts / spray records** — seventh instance of the pattern.
   KernelAg is free at entry and *explicitly* markets itself as replacing farm spreadsheets;
   Harvest Profit and Bushel above it; Farm Spray Pro for the spray half.
4. **Lawn care scheduling/billing** — Yardbook free, Jobber/Service Autopilot above.
5. **Trucking paperwork** — Transflo, TurboScan, CamScanner, Adobe Fill & Sign already serve it.
6. **Crop-share landlord statements** — no complaint exists to find. AgTalk crop-share threads are
   about lease terms, not tooling; everything else was extension-service or Form 4835 tax guidance.
   **This was hypothesis-first research and it produced nothing — the signature of an idea invented
   rather than found. Worth remembering as a discipline check.**
7. **Sign-shop management** — scored as ID 019 rather than dropped, because the evidence bar was met.
8. **MSP tooling via Spiceworks** — channel dead and cheap tier free.

### Structural findings worth carrying

1. **Both 15-scoring ideas cleared the "gap already filled" prior the same way: the gap is guarded,
   not unnoticed.** ID 017 is guarded by Intuit's 6-week-to-6-month app-store review; ID 018 by a
   market too small for a VC-backed vendor to chase. This is week 6's refined gate criterion
   producing winners for the first time, after week 6 applied it four times and got only feasibility
   penalties. **The refinement that made it work: look for a gate that raises a competitor's cost
   without raising the builder's *technical* difficulty.** A waiting period qualifies. A portal
   format integration does not.
2. **Vendor-SEO contamination, second consecutive week.** Several prices this run come from
   comparison sites and vendor blogs (softwareconnect, itqlick, dancingnumbers, spotsaas, mie-solutions,
   getapp). Under Mode B a price in a snippet is legitimate signal, but these are marketing documents.
   Where two sources disagreed (JobBOSS² "from $199/mo for 1 user" vs "starting at $200"), both are
   recorded. Treat all as approximate.
3. **A new positive shape: the decade-old open feature request.** Xero's tiered price list has been
   requested since **2012** and remains unbuilt on a product with millions of paying users. This is
   strictly stronger evidence than a forum complaint — it is documented, dated, quantified unmet
   demand from paying customers, with the vendor's own refusal attached. **Hunt this shape
   deliberately next week.**

### Deep dive note

Two-way tie at 15 between the two new rows — the first time the top of the backlog has been contested
by two ideas that both look buildable. Week 5's tie-break (prefer the row not marked *do not build*)
could not separate them. Broken toward **017 on monetization**, the only dimension where they differ:
017's buyer already pays $115–275/mo for the host product and the nearest substitute is $60/user/mo,
while **018 competes against a free spreadsheet and against a free calculator its own customer is
building in public** — precisely what reduced ID 003 to a conditional-NO. **ID 018 is the standing
deep-dive candidate for week 8**, and its deep dive must open on willingness-to-pay, not features.

### Guidance for next week

1. **If WebFetch is restored, target order:**
   [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237) first
   (seven weeks at the top); then the Craftybase lot-traceability feature page, which settles ID 003's
   go/no-go in a single fetch; then Canny-hosted boards filtered to declined/not-planned (still the
   one part of the feature-request class Mode B cannot reach); then re-validate IDs 001, 010, 017.
2. **If still Mode B, hunt the decade-old-open-request shape** across Lithium/Khoros vendor
   communities whose users are small businesses. Confirmed working: `community.xero.com`,
   `community.hubspot.com`. Untested and worth one query each: Zoho community
   (`help.zoho.com/portal/en/community`, which surfaced incidentally this run), Squarespace, Wix,
   Mailchimp, Constant Contact, Shopify's own ideas board. **Query shape that worked:**
   `site:<domain> "not planned" OR "not currently planned" <category> votes`.
3. **Mine `practicalmachinist.com` and `woodweb.com` properly** — both were only sampled. Office/admin
   subforums only. Untried sister forums, one query each: `weldingweb.com`, `hobby-machinist.com`,
   `printplanet.com`, `uksignboards.com`.
4. **Run the expired-premise check *before* scoring, not after.** It killed the best-looking wedge of
   the run this week. Any complaint whose thread is more than ~12 months old needs a "is this still
   true in 2026?" query before it earns a demand score.
5. **Do not re-research** (additions this week): QBO invoice feature restoration, Xero custom
   reporting, farm/grain/spray record keeping, lawn-care scheduling, trucking paperwork, crop-share
   landlord statements, sign/print shop management, MSP tooling — plus everything on the weeks 2–6 lists.
6. **Escalation, seventh consecutive run.** The block remains the binding constraint, but this week
   argues against fatalism: the channel week 6 wrote off as unreachable was reachable, and it produced
   the top idea. Allowlisting `news.ycombinator.com`, `hn.algolia.com`, `reddit.com`, `canny.io`,
   `ideas.gohighlevel.com`, `localsearchforum.com`, `support.google.com`, `community.shopify.com`,
   `apps.shopify.com`, `contractortalk.com`, `practicalmachinist.com`, `signs101.com`,
   `talk.newagtalk.com`, `community.xero.com`, `quickbooks.intuit.com`, `wordpress.org` and
   `sellercentral.amazon.com` remains the single highest-leverage change available.

---

## 2026-09-07 — Week 8

### Evidence mode: **B** (WebFetch UNAVAILABLE — eighth consecutive run)

STEP 0 control fetches re-run fresh, not assumed:

- `https://example.com` → **`EGRESS_BLOCKED`** — "Access to example.com is blocked by the network egress proxy."
- `https://en.wikipedia.org/wiki/Main_Page` → **`EGRESS_BLOCKED`** — same message.

Identical structured envelope to weeks 4–7. **Eight runs, zero variation.** WebFetch was not retried
after STEP 0; no curl or direct-HTTP workaround attempted.

### Honest read on signal quality: two new rows, both near-misses, and one re-score worth more than either

Two validated rows against a 4–6 target — reported as two, not padded. Neither is a build: ID 020
(14) and ID 021 (13) both have good demand evidence and both fail the cheap-tier check, at $49/mo
and $60/mo. **The run's most valuable output was a re-score of an existing row**, ID 017 rising
15 → 16 on a forcing function week 7 had not found. That is the backlog working as intended — the
persistent memory produced more value than the new research did.

Six kills, five of them on price. Four new working channels.

### The finding of the run: the QuickBooks Desktop sunset is ID 017's forcing function

Week 7 scored ID 017 on a structural gap (QBO Price Rules perpetually in beta, Plus/Advanced-only,
pulled from the new invoice experience; Xero's tiered price list open since 2012). Week 8 found what
turns that gap into a dated event:

- **QuickBooks Desktop has Price Levels. QuickBooks Online cannot import them.** Result text across
  three independent conversion-vendor domains: *"Price levels and advanced pricing rules set up in
  Desktop do not transfer when migrating to QuickBooks Online, and QuickBooks Online simply doesn't
  have a way to import these settings"*; QBO's Price Rules *"don't support quantity-based pricing"*;
  *"all custom pricing work must be rebuilt from scratch."*
- **The migration is compulsory and already running.** New Pro/Premier/Mac Plus subscriptions stopped
  Sept 2024; **Desktop 2023 lost all support 31 May 2026**; **Desktop 2024, the last non-Enterprise
  version, goes 30 Sept 2027.**

Every Desktop shop that ran customer price levels arrives in QBO before Sept 2027 and finds the
feature missing. Demand 4 → 5, composite 15 → 16, now the joint-highest row in the backlog.

**Caveat recorded on the row:** all three sources are conversion-vendor blogs. The claim is
consistent across three domains but has not been read on an Intuit page — a Mode A target.

**Shape worth generalising: a vendor sunset is a dated, non-optional migration of a known population
into a known gap.** This is a stronger forcing function than a regulation, because the population is
identifiable and the deadline is the vendor's own. Hunt product sunsets deliberately.

### The deep dive, and a deliberate change to the tie-break rule

ID 018 was revised **down** 15 → 14 during its own deep-dive prep: **QuoteBuddy** (Therness) sells
"Machine Shop Quoting Software with AI" to exactly this segment with published tiers starting at a
**free 3-quotes/month**. Week 7's whitespace 4 rested on "free spreadsheet → $199/mo, nothing
between", and that is no longer true. Whitespace 4 → 3. Its paid prices did not survive into result
text — a Mode A target.

That created a two-way tie at 14 with the new ID 020. **Week 7's monetization tie-break would have
handed the deep dive to 020 — and was deliberately not used.** Following it would have deep-dived an
idea whose cheap tier is occupied at $49/mo, on a dimension that has never once retired an idea here,
while deferring 018 for a second consecutive week against an explicit pre-commitment.

**New rule, grounded in this project's own record: when composites tie, prefer the higher Competitive
Whitespace.** Nine kills in this backlog are "gap already filled." Not one is "nobody would have
paid." Whitespace is the dimension that has actually been decisive, so it should break ties.

The 018 deep dive opened on willingness-to-pay as week 7 required, and the useful datum was found:
**CNCCookbook sells G-Wizard, a calculator, to this same audience at $79.99 for 2 seats/1 year (list
$99), lifetime $215.99.** Machinists demonstrably pay ~$50–100/yr for a single-purpose calculator
that does not touch revenue. So WTP exists but is **capped near $100–150/yr**. Priced at $149/yr.
Verdict **conditional-YES gated on pre-selling ten annual licences before any code is written** —
the same discipline as ID 003's conditional-NO, applied before the build rather than after.

### Channels tested — four new and productive

**NEW and productive: `biggerpockets.com` forum 32 (Commercial Real Estate).** Best Mode B behaviour
since `sellercentral.amazon.com`: it returns member post **content**, not just titles. Produced ID
020. **Its residential forums (52, 899) are closed** — the tooling there is free-to-cheap (PayHOA
free under 31 homes, sub-$10 Etsy trackers) and members openly advise using a spreadsheet.

**NEW and productive: `insurance-forums.com`.** XenForo, title queries work, behaves like
`practicalmachinist.com`. Produced ID 021 and a hard price datum (Applied → Xanatek IMS ~$200/mo).

**NEW and productive: `productideas.xero.com` (UserVoice).** **Completes week 7's channel rule:
Lithium/Khoros AND UserVoice boards work under Mode B; Canny does not.** Returned Xero's refusals
verbatim ("no plans" for a homepage widget, the Approve-button default, Canadian payroll;
multi-entity consolidation "not currently planned"). Note generic `site:uservoice.com` returns
nothing — query the vendor's own subdomain.

**NEW and useful for a different purpose: `flippa.com`.** Listing *titles* carry real asking prices
and MRR ("$44K rev, $8.5K profit in 10 mos, $3.9K MRR, 77 subs, 5.0-star Chrome extension", asking
$49K), and Chrome extensions were put at **24–40× monthly revenue in 2026**. This is the project's
first genuine **monetization benchmark** channel — use it to sanity-check deep-dive pricing, not to
source ideas.

**Also indexed and usable, categories closed:** `printplanet.com`, `woodweb.com` (Business and
Management Forum — mined properly this run, as week 7 asked), `weldingweb.com`, `hoatalk.com`,
`forum.squarespace.com`, `autoshopowner.com`, `cleaningtalk.com`, `selfstoragetalk.com`.

**Dead this run:** `reddit.com` (site-scoped queries returned zero reddit results, twice — consistent
with all prior weeks); `community.mailchimp.com`; `hvac-talk.com` (intercepted by vendor pages);
generic `site:uservoice.com`.

### Kills (6, five of them on price)

1. **Xero delivery notes / packing slips** — **expired-premise screen, second solo kill, fired inside
   one query.** An official Xero refusal ("a packing slip button isn't something the team have
   planned to work on") against users asking "for over 2 years" — and result text states Xero **has
   since shipped packing slips in new invoicing**. Real complaints, real refusal, both out of date.
2. **Print-shop MIS** — Morning Flight gives away free estimating software ("not a demo and yours to
   keep") with a $145 one-time Passport edition. Floor is free.
3. **Self-managed HOA** — PayHOA free under 31 homes, then $0.99/home/mo.
4. **Law-firm IOLTA / three-way reconciliation** — TrustBooks $39/mo, plus Clio/CosmoLex/MyCase; and
   the only quantification found is Clio's own report. Fails on both legs.
5. **Squarespace request-a-quote** — a textbook decade-old-open-request find, killed by QuotePlugin
   at $17/mo and a free Elfsight widget. **The instructive kill of the run.**
6. **Xero multi-entity consolidation** — Joiin from $23/mo, in Xero's own app store.

Plus one that never reached a row: **a SaaS price-hike tracker** — toolrelief, vendorbenchmark and
licenseware all publish one **free** as content marketing.

### Structural findings worth carrying

1. **Finding the open request is not finding the open market.** Week 7 told this run to hunt the
   decade-old-open-request shape. It worked — Squarespace's "Request a Quote Option? Why is this
   still not available" is exactly that shape, and Xero's packing-slip refusal is too. Both died at
   the next check, one to a $17/mo plugin and one to the vendor having shipped it. **The shape finds
   demand, not whitespace. Always pair it with the cheap-tier check and the expired-premise check in
   the same breath — never score on the request alone.**
2. **The cheap-tier check is now the dominant filter.** Five of six kills were price. Demand evidence
   is no longer the scarce input; an unoccupied price tier is.
3. **Vendor-SEO contamination, third consecutive week and worst yet.** The QBD claim, the CAM error
   rate (IREM 40%, relayed by vendors), and the insurance underpayment figures ($23,400 found, 15–25%
   of statements underpaid, Vertafore's 31%) all come from parties selling the fix.
4. **New sub-rule: a vendor name inside a forum thread may be seeded.** The April 2026 BiggerPockets
   post praising PigJet has the shape of placed content. Recorded on the row rather than counted.

### Guidance for next week

1. **If WebFetch is restored, target order:** [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237)
   first (eight weeks at the top); then the four single-fact checks this run generated, each of which
   moves a score — **CapVeri's $49/mo tier** (does it include reconciliation? if not, ID 020 becomes
   15 and a build candidate), **QuoteBuddy's paid prices** (ID 018's whitespace), **an Intuit page on
   Desktop price levels not migrating** (ID 017's new demand-5), and the **Craftybase lot-traceability
   page** (settles ID 003). Then Canny boards filtered to declined/not-planned.
2. **If still Mode B, hunt vendor sunsets and end-of-life migrations.** This run's best finding came
   from one. Live 2026–27 candidates already surfaced and unmined: **Microsoft Dynamics GP** (new
   subscription sales stop 1 Apr 2026), **Backup Exec** (no in-family migration path), **Xero Global
   Pay Run** (retired after Apr 2026), and ~70 Microsoft products retiring through 2026. Ask in each
   case: what does the stranded population *lose* that the destination product does not have?
3. **Mine the new channels properly.** `biggerpockets.com` forum 32 was productive on the first pass —
   go back for lease abstraction, escalation clauses and estoppels. `insurance-forums.com` beyond
   commissions. Untried sister forums, one query each: `garagejournal.com`,
   `contractortalk.com` sister sites already used, `pumper.com`, `towforce.net`.
4. **Run the cheap-tier check FIRST, before writing any evidence up.** Two ideas this week
   (Squarespace, HOA) had excellent demand evidence written up before the price check killed them.
   Reversing the order would have saved a third of the run.
5. **Do not re-research** (additions this week): Xero delivery notes/packing slips, Xero multi-entity
   consolidation, print-shop MIS, self-managed HOA tooling, law-firm trust accounting, Squarespace
   quote flows, SaaS price-hike trackers, small-landlord residential tooling, QBD→QBO migration as a
   service — plus everything on the weeks 2–7 lists.
6. **Escalation, eighth consecutive run.** Unchanged and now quantified: four specific score-moving
   facts were unreachable this week for want of four page fetches. Allowlisting
   `news.ycombinator.com`, `hn.algolia.com`, `reddit.com`, `canny.io`, `biggerpockets.com`,
   `insurance-forums.com`, `productideas.xero.com`, `community.xero.com`, `quickbooks.intuit.com`,
   `practicalmachinist.com`, `woodweb.com`, `capveri.com`, `flippa.com`, `localsearchforum.com`,
   `support.google.com`, `community.shopify.com`, `apps.shopify.com`, `contractortalk.com`,
   `signs101.com`, `talk.newagtalk.com`, `wordpress.org` and `sellercentral.amazon.com` remains the
   single highest-leverage change available.

---

## 2026-09-14 — Week 9

### Evidence mode: **B** (WebFetch UNAVAILABLE — ninth consecutive run)

Step 0 ran first, before any research. Both probes failed identically and immediately:

- `https://example.com` → `{"error_type":"EGRESS_BLOCKED","domain":"example.com","message":"Access to example.com is blocked by the network egress proxy."}`
- `https://en.wikipedia.org/wiki/Main_Page` → same error, same shape.

Note the error is now **explicitly an egress-proxy policy block**, not an ambiguous 403 —
consistent with weeks 2–8 and with the allowlist hypothesis. No retries were attempted
during the run, and no curl/direct-HTTP fallback was tried, per the brief.

### Honest read on signal quality: the lowest-yield week of the project for new ideas — and the most useful re-score

One new row (ID 022, composite 13), fifteen candidates killed, **two backlog rows re-scored**.
Judged on new ideas alone this was the weakest run in nine weeks. Judged on what actually
changed the backlog, it was not: the week's best work was **closing week 8's open question on
ID 020 and finding the platform-risk evidence against ID 017**. Both moved real rows.

### The finding of the run: the cheap-tier check now kills *backlog rows*, not just candidates

Week 8 left an explicit gate on ID 020: *"Do not build until the CapVeri $49 tier is read
under Mode A."* Mode A never arrived, but **two sharper Mode B queries resolved it anyway**,
and resolved it against the idea. Result text gives CapVeri **Starter $20/mo**, **Pro $49/mo**,
**Business $99/mo**, with the flat statement that **"All CapVeri plans include CAM
reconciliation"**. Independently, **ManageCasa Base is $45/mo for up to 25 units** with CAM
reconciliation, and **CAMAudit sells single audits at $79**. A second query returned a
different CapVeri ladder (Reconcile $99 / Control $249 / Defend $499) — unreconciled, and
immaterial, because ManageCasa alone occupies the sub-$50 tier. ID 020: Whitespace 2 → 1,
composite 14 → 13, and a flat do-not-build.

**Two lessons, both now standing rules.**
1. **Re-run the cheap-tier check on a row immediately before deep-diving it.** ID 020 was
   the scheduled deep-dive target this week. Two queries turned it into a kill. A deep dive
   would have been a wasted run.
2. **A Mode-A-gated question is often answerable under Mode B with a better query.** Eight
   weeks of "this needs Mode A" had become a way of deferring. One of the four deferred
   facts fell to two ordinary searches. The other three should be retried the same way.

### The second finding: ID 017's thesis has an expiry date, and Intuit is writing it

**QuickBooks Online shipped native sales orders in January 2026** — Plus, Advanced and Intuit
Enterprise Suite, or the Inventory add-on on lower plans — with custom fields, smart search,
attachments, bundles and convert-to-PO added through 2026. Sales orders were the canonical
twenty-year "Desktop has it, QBO doesn't" gap, complete with a six-page community thread.
Intuit closed it. ID 017 sits in exactly that class of gap, and its own week-8 note named
this as the biggest risk. **Whitespace 4 → 3, composite 16 → 15.** The Xero half — a
tiered-price-list request open since 2012 — is untouched and remains the durable half.

This also kills week 8's suggested shape ("a QBO-side rebuild of a specific Desktop feature
other than price levels") on its first query. Third solo kill for the expired-premise screen.

### Channels tested — one clear win, three new-but-closed, two dead

**NEW and productive: `sellercommunity.com` / `community.squareup.com` (Square Seller
Community).** Khoros, deeply indexed, returns seller frustration *text*: *"Two+ years down
now… no update available on this Feature Request"*; *"STILL no update on this??? This thread
is over 2 years old!"*; Square reps who *"whip out the canned-response book."* Extends the
board rule: Lithium/Khoros and UserVoice work, Canny does not. **But both gaps it surfaced
died at the next check** (Square shipped Packages natively; Bitship sells digital delivery at
$9/mo) — the channel finds demand, not whitespace, exactly as week 8 warned.

**NEW, indexed, categories closed:** `selfstoragetalk.com` (real price complaints — SiteLink
*"way too expensive"* — but EMove and CCStorage are free-to-nearly-free), `plowsite.com`
(dense billing threads, occupied by Gopher/Plowsaver/SG Advantage/QuickBooks),
`discussions.probrewer.com` (TTB Tamer and BROPly already there). `edugeek.net` surfaced once,
usefully, on the Publisher EOL thread. `lawnsite.com` re-confirmed as a second domain for
contractor insurance topics.

**Dead this run:** `central.toasttab.com` and `community.clover.com` (documentation pages
only, no forum content); `community.wix.com` (returns Velo/dev threads, no price anchors);
`community.etsy.com` (thin); site-scoped queries with a **path** (`site:biggerpockets.com
forums/32 …`) return junk — **scope to the domain, put the forum number in as a plain word**.

### Kills (15 candidates, 11 of them on price)

1. **QBO sales-order rebuild** — expired premise, Intuit shipped it Jan 2026.
2. **Square Appointments packages/session credits** — expired premise (Square ships Packages),
   plus NextSessio $29/mo and Punchpass from $59/mo.
3. **Square Online digital-file delivery** — Bitship $9/mo, SendOwl.
4. **Self-storage under 100 units** — EMove *"very inexpensive"*, CCStorage free signup.
5. **Brewery TTB BROP/excise** — TTB Tamer, BROPly, VicinityBrew. Same shape as the COLA kill.
6. **Small-fleet DQ files** — FleetCollect $14/mo, DOTDriverFiles $5/driver/mo, MyDQFile $4.95.
   A competitor was named *inside* the forum thread by a carrier using it.
7. **Producer licence/appointment/CE tracking** — effectively free (NIPR PDB, Sircon, SureLC).
8. **Exemption/resale certificate management** — Numeral free to 50 certificates; demand all
   advisory, no seller complaint.
9. **Snow-removal billing** — Gopher, Plowsaver, SG Advantage; QuickBooks suffices seasonally.
10. **Job-shop material certs / C-of-C** — practice-sharing, not a gap; ERP-bundled ($149/mo).
11. **Restaurant invoice / food-cost tracking** — no primary complaint found; MarginEdge and
    Restaurant365 own it.
12. **Microsoft Publisher EOL (.pub refugees)** — the best forcing function of the run
    (1 Oct 2026 for M365 subscribers) and a genuine complaint (*"hundreds or thousands"* of
    files, converting individually *"ludicrous"*), killed by free substitutes (LibreOffice
    Draw, Scribus, PublishMedia free tier, Canva free for nonprofits) and by being a one-time
    need two weeks from expiry.
13. **Dynamics GP → Business Central** — ERP-scale, partner-led rebuild work.
14. **Xero Global Pay Run retirement** — Talenox and JustLogin already advertise the migration.
15. **Chrome-extension price-hike refugees** — no primary signal at all; the shape returned
    only monetization how-to content. Do not retry this query shape.

### Structural findings worth carrying

1. **The sunset vein under-performed.** Week 8 recommended it on the strength of ID 017. Four
   sunsets were tested (GP, Global Pay Run, QBD feature-loss, Publisher) and all four died —
   because a sunset with a large stranded population **attracts migration vendors and free
   substitutes before the deadline arrives**. The vein works only when the destination's gap
   is (a) narrow, (b) unglamorous, and (c) still open close to the date. QBD price levels
   had all three; Publisher's .pub archive had none.
2. **Absence of competitors is now formally a yellow flag in the scoring, not a bonus.** ID 022
   is the first row in nine weeks where the cheap-tier check found nothing, and its deep dive
   concludes conditional-NO for that reason: payroll platforms, free COI tools and brokers
   doing audit prep as a free retention service are the likeliest explanation.
3. **Vendor-SEO contamination, fourth consecutive week.** Every price in this run's CAM
   re-score, the $5,500 → $25,000 premium swing, and the "40% of audit adjustments are
   subcontractor-related" figure come from parties selling the fix.
4. **Two query-shape lessons.** Site-scoped queries must scope to the *domain* only — adding a
   path (`forums/32`) breaks them. And exact-phrase wish queries (*"I wish there was a tool
   that"*) returned pure listicle content for the second time; retire that shape under Mode B.

### Guidance for next week

1. **If WebFetch is restored, target order unchanged:** [news.ycombinator.com/item?id=48045237](https://news.ycombinator.com/item?id=48045237)
   first (nine weeks at the top), then **QuoteBuddy's paid prices** (ID 018's whitespace), the
   **Craftybase lot-traceability page** (settles ID 003), and **an Intuit page on Desktop price
   levels not migrating** (ID 017's demand-5 rests on three conversion-vendor blogs). The
   CapVeri question is now closed — remove it from the Mode A list.
2. **Before anything else, retry the remaining Mode-A-gated facts as sharpened Mode B
   queries.** That trick worked this week and the deferred list has been treated too
   reverently.
3. **Re-run the cheap-tier check on the deep-dive target before deep-diving it.** Next in line
   after this week's re-scores: IDs 011 and 021 are both flat do-not-builds at 13, so the next
   genuinely eligible target may have to come from new research. Expect a deep dive only if a
   new row clears 13.
4. **Validate or retire ID 022 quickly.** One query shape decides it: someone asking for
   *audit-prep software* (not complaining about an audit bill) on `contractortalk.com`,
   `lawnsite.com`, `plowsite.com` or `insurance-forums.com`. If nothing surfaces in two
   queries, mark it do-not-build and move on — do not carry it for three weeks.
5. **Fresh vein to try, since the sunset vein is spent:** vendor communities of *paid*
   small-business platforms whose users are compelled to stay (Square done; try
   `community.gusto.com`, `community.waveapps.com`, `community.godaddy.com`), filtered to
   threads where the vendor's own staff reply with a refusal. Pair with the cheap-tier check
   in the same breath — this week's Square finds prove the channel alone is not enough.
6. **Do not re-research** (additions this week): QBD→QBO feature restoration of any kind,
   Square digital delivery, Square session packages, self-storage software, brewery TTB
   reporting, DOT driver-qualification files, insurance licence/appointment tracking,
   exemption-certificate management, snow-removal billing, job-shop material certs,
   restaurant food-cost tracking, Microsoft Publisher migration, Dynamics GP migration,
   Xero Global Pay Run — plus everything on the weeks 2–8 lists.
7. **Escalation, ninth consecutive run.** Unchanged. Add `sellercommunity.com`,
   `community.squareup.com`, `capveri.com`, `managecasa.com`, `selfstoragetalk.com`,
   `plowsite.com`, `lawnsite.com` and `discussions.probrewer.com` to the previously requested
   allowlist. One counter-argument weakened this week — one deferred fact fell to a better
   Mode B query — but three remain unreachable, and every one of them gates a real score.

---

## 2026-09-21 — Week 10

### Evidence mode: **B** (WebFetch UNAVAILABLE — tenth consecutive run)

Step 0 ran first, before any research. Both probes failed identically and immediately:

- `https://example.com` → `{"error_type":"EGRESS_BLOCKED","domain":"example.com","message":"Access to example.com is blocked by the network egress proxy."}`
- `https://en.wikipedia.org/wiki/Main_Page` → same error, same shape.

Explicit egress-proxy policy block again, consistent with weeks 2–9. No retries during the run,
no curl/direct-HTTP fallback, per the brief. **Ten runs, ten blocks: treat Mode A as gone, not
pending.** See the guidance section — the standing escalation request is now argued differently.

### Honest read on signal quality: a cleanup week, and a good one

One new row (ID 023, composite 10, itself a negative finding). **Five existing rows re-scored,
four of them into flat do-not-builds.** Eight further candidates killed. Judged on discovery this
ties week 9 as the weakest run of the project; judged on backlog accuracy it is the strongest.
The top of the backlog was carrying three rows at 13 whose scores did not survive contact with
one query each. That is worth more than a fourth idea nobody would build.

### The finding of the run: week 9's "deferred facts fall to better queries" rule is now proven

Week 9 discovered this once and flagged it as a lesson. This week it was applied deliberately as
the run's opening move, to **three** questions this project had been carrying as "Mode A only" —
some for six weeks. **All three resolved, in one or two ordinary searches each:**

1. **Craftybase lot→customer reverse traceability (gated ID 003 since week 6).** It ships it.
   Result text: *"show you exactly which batches, orders, and customers are impacted"* and
   *"identify which order was shipped a product manufactured using a specific lot number."*
   ID 003's one stated door closed. Whitespace 2 → 1, composite 13 → 12.
2. **Intuit's own page on price levels not migrating (gated ID 017's Demand 5 since week 8).**
   Found, on Intuit's domain: Price Levels *"is not an available feature in QuickBooks Online"*,
   workaround is duplicating items, Price Rules *"only available in Advanced and Plus."* The
   three-conversion-vendor-blogs caveat is retired. No score change; confidence materially up.
3. **QuoteBuddy's paid prices (gated ID 018's whitespace).** The one that did *not* resolve —
   four query shapes returned the pricing page URL and the tier *names* (Free 3 quotes/month,
   Starter, Professional, Business) but never the figures. Recorded as still unresolved.

**Two for three, at a cost of about five searches.** The standing instruction is now: a question
marked "needs Mode A" is a question that has not been queried hard enough. Retry every one of
them at the start of each run before researching new ground.

### The second finding: the pre-deep-dive check killed the scheduled target for the second week running

Week 9 made it a rule after ID 020 died on the way to its own deep dive. This week ID 021 —
selected under *both* standing tie-breaks — died the same way. Week 8's gate on it was "revisit
only if a Mode A pass shows the sub-$50 single-producer tier genuinely empty." Mode B answered:
**Insurstein** is described doing the exact MVP (*"import statements, auto-match to policies,
spot missing commissions, and calculate producer splits by carrier and line of business"*), and
**AgencyComp** markets the exact wedge (*"does not require you to purchase an expensive CRM"*,
three plans, no long-term contracts). The $59–72 floor was reconfirmed on a second domain.
Whitespace 2 → 1.

The dive then fell to ID 011, whose own pre-dive check found the platform risk had materialised
(Shopify documents native purchase orders **and** supplier management, and is soliciting feedback
on extending them) and the cheap tier had **fallen from $24.99/mo to $9.99/mo**. Verdict NO,
marked Deep-Dived — which at least stops it consuming tie-break attention, as it had in three of
the last five weeks.

### The third finding: an empty cheap-tier check means search harder, not build

ID 022 was scored last week partly on "no dedicated premium-audit-prep product surfaced at all",
recorded then as a yellow flag. It was a false negative. **workerscompauditprep.com** sells a
Construction Audit Prep Kit *and* an **Audit Packet Builder subscription** that uploads files,
extracts values and generates the packet — the ID 022 MVP, shipped. Its demand test (a contractor
asking for the *tool*, not complaining about the *bill*) also returned nothing in two query
shapes. Whitespace 3 → 1, composite 13 → 11.

**Week 9's yellow-flag rule should be upgraded to a stop:** when the cheap-tier check comes back
empty, assume the query was wrong and run two more query shapes before scoring Whitespace above 2.

### Channels — one excellent new find, one useful, four dead, and a third revision of the board rule

**NEW and excellent: `community.waveapps.com`.** Vanilla-hosted, deeply indexed, and it returns
*verbatim vendor staff refusals* — the ID 017 evidence shape, which is the strongest this project
knows. Four separate refusals surfaced in one query (*"no plans to add those features to wave"*;
*"Adding recurring bills isn't currently on our roadmap"*; *"Still no plans to have this feature
added"*; *"There are currently no plans to implement"*), with user text alongside (*"All the
options presented so far by WAVE are cumbersome"*; *"most of us that use WAVE are not
accountants"*). **But the platform is closed** — no app marketplace, and the public API cannot
read transactions or reports or create bills (ID 023). Great channel for learning what small
businesses lack; useless as a build target. Mine it for *category* signal, not Wave products.

**NEW and useful: `communityhub.sage.com`** (formerly Sage City). Indexed, returns member text
(*"Why developers are abandoning Sage 50 US"*). Caveat: Sage 50 is 32-bit and its SDK is the
QuickBooks-Desktop-SDK problem again — feasibility 2. Mine it for Sage *cloud* only.

**Board rule, third revision.** Lithium/Khoros (HubSpot, Xero, Square), UserVoice
(`productideas.xero.com`) and now **Vanilla** (Wave) work under Mode B. **Canny does not. And
`Aha!` does not** — all three Sage 50 idea portals (`sage50us`, `sage50ca`, `sage50uki`
`.ideas.aha.io`) index only as status and category *pages*, with no idea text and no vote counts,
exactly like Canny.

**Dead this run:** `community.gusto.com` and `community.godaddy.com` (both return vendor marketing
and third-party review sites — the two "fresh vein" targets week 9 recommended, so that vein is
now half spent, with `community.waveapps.com` its single success); `pumper.com` / `promonthly.com`
(editorial and product spotlights only; the forum exists but is not indexed); `thehulltruth.com`
(indexed but thin for business topics — one 2019 marina thread).

### Kills (8 candidates)

1. **EPA/AIM Act refrigerant recordkeeping (Subpart C, live 1 Jan 2026)** — the best forcing
   function of the run (15 lb threshold down from 50, three-year records, *"no grace period"*),
   dead at the cheap-tier check within one query: **RefriComply $29/mo**, RefGuard
   $1,499 lifetime → $149/branch/mo, Refritrak, above them Fexa Trakref and Nuvolo. Eleventh
   instance of the pattern and the fastest yet.
2. **Wave invoice deposits / partial payments** — expired premise; Wave now documents partial and
   instalment payments, deposits on estimates and customer credit accounts. Fourth solo kill for
   the expired-premise screen.
3. **Wave recurring bills** — refusal is real, but the API cannot create bills. Unbuildable.
4. **2026 W-2 qualified tips / overtime (codes TP/TT)** — week-3 Demand-3 ceiling, no employer
   complaint exists; work lands inside payroll systems anyway.
5. **Small freight-broker carrier vetting** — remedy is a service (factoring companies do the
   reliable checks); software half owned by Highway and Carrier Assure.
6. **Marina / boatyard management** — one 2019 thread; DockMaster, MarinaOffice, BiT, Molo, Dockwa.
7. **HVAC manufacturer warranty-claim tracking** — practice-sharing, not a gap complaint;
   InsightPro sells the manufacturer side.
8. **Sage 50 add-ons of any kind** — 32-bit SDK, feasibility 2 for this builder.

Plus **ID 007 re-scored down** on the same logic as a kill: Oregon and Colorado exempt producers
under **$5M** revenue and California under **$1M** in-state, so the "small brand" buyer this row
was built for is statutorily exempt — and **EPR Insights is a $15/mo Shopify app** already sitting
in the distribution channel the idea would have used.

### Query shapes — what worked and what to retire

- **Worked:** vendor-community site-scoped queries carrying *refusal vocabulary*
  (`"not planned" OR "no plans" OR "workaround"`). This is now the single highest-yield shape the
  project has. It produced the Wave channel on the first try.
- **Worked:** naming a competitor and asking for the tier directly (`CommissionTrac OR "Commission
  Tracker" OR AgencyBloc pricing 2026 … per month`) — returned three real floors in one query.
  Use this shape for every cheap-tier check from now on; it beats category queries decisively.
- **Failed, retire:** the Chrome-extension shape (`"used to be free" now subscription paywall`)
  returned paywall-*bypass* extensions and monetization how-to content — a homonym trap. This is
  the second consecutive week a browser-extension probe has returned nothing usable.
- **Failed:** `site:`-scoped queries against Aha! idea portals (status pages only, no content).
- **Caution:** `site:` queries against `hvac-talk.com` and `pumper.com` returned mostly
  *off-domain* results — when a site-scoped query returns other domains, the site is not indexed
  for that shape; stop rather than re-query.

### Guidance for next week

1. **Open with the deferred-facts retry, again.** It has now paid twice. Remaining list, all
   retryable under Mode B: **QuoteBuddy's paid tiers** (ID 018's whitespace, four shapes failed
   this week — try review aggregators and `alternativeto`, not the vendor site), and
   **AgencyComp's three plan prices** (would confirm ID 021's kill, though the verdict does not
   depend on it).
2. **The deep-dive slot needs a decision.** After this week's re-scores there is **no
   non-deep-dived row above 13, and the only 13 (ID 020) is a confirmed do-not-build.** Either
   new research clears 13, or the slot should go to **re-validating ID 001 (16)** — the
   accessibility scan / fix pack, deep-dived 2026-07-31 run 2 and never re-checked in eight
   weeks. Given that this project's last five pre-dive checks have all moved scores, ID 001's
   16 should be treated as unverified rather than as the backlog's anchor.
3. **Run the upgraded cheap-tier rule:** an empty result means two more query shapes before
   scoring Whitespace above 2. ID 022 is the cautionary case.
4. **Best remaining vein: vendor communities with refusal vocabulary, on platforms that have a
   real app marketplace.** The Wave finding shows the shape works but that a closed platform
   wastes it. Untried targets that are both indexed-looking and *open*: `community.keap.com`,
   `community.pipedrive.com`, `community.mailchimp.com`, `community.constantcontact.com`,
   `community.bigcommerce.com`, `community.zoho.com`. Screen for an app marketplace **before**
   researching the gap — that check costs one query and would have saved this week's ID 023.
5. **One-query follow-up worth doing:** the Clover feature-loss complaint (*"promised reports to
   reconcile daily sales but then made an update to take away report details"*). Feature loss is
   this project's highest-rated wedge shape; the obstacle is that `community.clover.com` is dead
   and the evidence sits only on review aggregators.
6. **Do not re-research** (additions this week): maker COGS / batch tracking in any form (ID 003
   closed), insurance commission reconciliation (ID 021 closed), workers' comp audit prep (ID 022
   closed), Shopify purchase-order tooling (ID 011 closed), packaging EPR for small brands
   (ID 007), refrigerant / AIM Act compliance, tips-and-overtime W-2 reporting, freight-broker
   carrier vetting, marina management, HVAC warranty claims, Wave add-ons of any kind, Sage 50
   add-ons — plus everything on the weeks 2–9 lists.
7. **Escalation, tenth consecutive run — and the argument has changed.** For nine weeks the case
   for an allowlist was "three deferred facts gate real scores." Two of those three fell to Mode B
   queries this week, so that case is now weak, and it should be stated honestly: **Mode B is
   doing more of the job than this log has been giving it credit for.** The residual case for
   Mode A is narrower but real, and it is one thing: **the Ask HN thread
   ([item?id=48045237](https://news.ycombinator.com/item?id=48045237))**, whose comment bodies are
   hundreds of self-qualified demand statements from people who have already looked for a tool and
   would pay $10–20/month — an evidence source with no Mode B substitute, and the single best
   answer to this project's real bottleneck, which is **finding demand that is not already
   served**, not verifying prices. If one allowlist entry is possible, ask for
   `news.ycombinator.com` alone. Previously requested hosts remain on file.

---

## 2026-09-28 — Week 11

### Evidence mode: **B** (WebFetch UNAVAILABLE — eleventh consecutive run)

Step 0 run first, before any research, as instructed. Both control URLs failed identically:

- `https://example.com` → `{"error_type":"EGRESS_BLOCKED","domain":"example.com"}`
- `https://en.wikipedia.org/wiki/Main_Page` → `{"error_type":"EGRESS_BLOCKED","domain":"en.wikipedia.org"}`

The error is now a *named* egress-proxy block rather than a bare 403, which is a small but real
change in the failure signature — it confirms an allowlist, not a transient network fault. No retries,
no curl, no direct HTTP. **The block is permanent for this environment as configured; treat the Step-0
check as a formality that costs two calls and stop expecting it to flip.**

### Honest read on signal quality: no new ideas, and the two best results of the run were re-checks

**Zero new validated ideas.** Twenty-eight queries, eleven channels, six verticals, and nothing cleared
the two-independent-primary-source bar *and* survived the cheap-tier check. Reported as zero rather
than padded, per the brief.

That said this was not a wasted week — it was the most consequential week for the *existing* backlog
since the project started, because it removed the anchor. The ranking of what mattered:

1. **ID 001 falls 16 → 13.** The single most important result in eleven weeks.
2. **ID 018 falls 14 → 12**, on a deferred fact carried since week 9 that fell to two queries.
3. **ID 020 deep-dived, verdict NO**, in one query.

### The finding of the run: ID 001's price chasm closed, and the backlog lost its anchor

ID 001 (honest accessibility scan + platform-specific fix pack, explicitly not an overlay) has sat at
**16** since 2026-07-31 run 2 — the highest score this project ever awarded — and was never re-checked
in nine weeks. Week 10's log flagged exactly this: *"ID 001's 16 should be treated as unverified rather
than as the backlog's anchor."* It was right.

The row's entire thesis was a **price chasm**: overlays at $10–59/mo that demonstrably do not work,
agency audits at $1,250–25,000, and nothing in between. Three queries this week found the middle
occupied at every rung, **all of it inside the Shopify App Store** — the distribution channel the idea
would itself have used:

- **Patrol — free full audit with continuous monitoring, plus automated fixes written into the theme's
  source code, from $200/month.** This is ID 001's product, shipped, and explicitly not an overlay.
- The *honest-scanner* half is near-commoditised: **Appify Basic $4.99/mo**, whose Advanced plan
  "includes an audit feature powered by **axe-core**, which runs a headless browser scan of your live
  store and evaluates against WCAG criteria" — the MVP's core engine at five dollars a month;
  **shoplab Accessibility Check $10/mo**; **Ai Accessibility free / $6.99 / $12.99**;
  **Accessibility Way $39/mo**; **UserWay Auto AI from $39/mo**.
- The category now has its own roundup layer, and the detail that settles it: **TestParty — cited in
  ID 001's ORIGINAL evidence as a source — today publishes "Best Shopify Accessibility Apps in 2026:
  12 Overlays, Scanners, and Fixers Compared."** A source that once supplied the row's demand evidence
  now supplies its kill.
- The services side filled too: maintenance plans **$300–1,800/mo**, SMB audits **$1,500–5,000**. So
  "nothing between $59 and $1,250" is false on *both* sides of the chasm.

**Demand went UP while whitespace collapsed.** Demand 4 → 5 on newly quantified, dated figures (5,006
federal ADA Title III filings in H1 2026; ~6,176 projected; ~79% e-commerce; ~20% of defendants running
an overlay; 800+ accessiBe installs sued anyway; demand letters seeking $10,000–25,000; 64% of defendants
under $25M revenue). Whitespace 4 → 1. Monetization 4 → 3. **16 → 13.**

**This is the cleanest demonstration the project has produced that demand and whitespace are independent
axes.** Severe, growing, well-documented, legally-compelled pain told us nothing about whether the market
was open. Weeks 1–10 kept discovering this one kill at a time; ID 001 shows it inside a single row, with
the *same* pain getting worse while the opening shut.

### The second finding: a nine-week deferred fact fell to two queries, and killed ID 018

Week 9 failed on **four** query shapes to find QuoteBuddy's paid tiers; week 10 listed it as the top
deferred fact. Two shapes this week returned it. **QuoteBuddy — "Machine Shop Quoting Software with AI"
(`quotebuddy.therness.com`) — is $29/month founding rate for the first 50 shops, locked for the life of
the account with no annual contract, and $59/month thereafter**, with a 14-day no-card trial and a free
tier of three quotes a month. It also publishes shop-facing comparison content, so it is actively
courting ID 018's exact buyer.

ID 018 was *defined* as a sub-$50 job-shop quoting calculator. Its own 2026-09-07 deep dive recommended
**$39/mo** — which lands between QuoteBuddy's two tiers with no feature argument for the gap. Whitespace
3 → 1, composite 14 → 12.

**Rule confirmed for the third time: deferred facts fall to better query shapes, not to Mode A.** The
shape that worked was week 10's recommended one — name the vendor and ask for the price directly
(`"quotebuddy" machine shop "$29" OR "$59" per month founding shops pricing`). Retry every deferred
fact with the vendor-name-plus-price-token shape before ever deferring it again.

### The third finding: the deep-dive slot is now structurally broken

ID 020 took the slot by rule as the highest never-deep-dived row (13). The pre-dive check killed it in
**one** query — the fourth consecutive week the pre-dive check has moved or killed the scheduled target.
Three vendors absent from the week-8/9 sweeps have appeared: **Kardin** (whose own marketing sentence —
"expense pools, caps, base years, pro-rata shares, and occupancy-based gross-up calculations" — is
ID 020's complete MVP feature list), **Waltre** (explicitly for smaller commercial landlords), and
**Zedly AI** (publishing the category roundup). Verdict NO, no build plan published.

**The structural problem, now flagged two weeks running and worse after this week's moves: there is no
never-deep-dived row above 12.** Filling the slot by rule next week guarantees another "verdict NO"
write-up on a row already leaning negative. **Recommendation: make the slot conditional — dive only a
row at 13+, otherwise spend the slot on re-validation, which this week returned more than any dive
would have.**

### Channels — one new, four dead, and one named source now unavailable

**NEW and good: `appraisersforum.com`.** XenForo, well indexed, returns member *text* not just titles.
Two real quotes in one query: **"Alamode is too expensive for me"** and a wish for **"one that was $30 a
month unlimited"**. The vertical itself closed the same hour (ClickFORMS Spark $12/$49, ACI $12–48/$49,
Anow $49 — the $30 wish is already met), and UAD 3.6 is unbuildable here (GSE verification from both
Fannie and Freddie is an approved-vendor gate, not a feature). **Keep the channel for adjacent pain;
never research appraisal form software.**

**`site:reddit.com` exact-phrase shapes returned ZERO reddit results** — not thin, zero, across two
attempts with different phrasings. Reddit is one of the brief's named priority sources and it is
effectively unavailable under this search backend. Do not spend further queries on it; vendor
communities and XenForo trade forums are the working substitutes. **This is worth stating plainly
because it is a permanent constraint, not a bad query.**

**Dead this run:** `support.bigcommerce.com` (Salesforce Lightning — results are literal "loading" pages,
the Canny/Aha! failure mode again; **add Salesforce Experience Cloud to the unindexable-board list**);
`community.hubspot.com` under refusal vocabulary (returns only announcements and changelogs — the shape
that works elsewhere fails here); `community.clover.com` (re-confirmed dead, week 10's item 5 closed);
`forum.wixstudio.com` (indexed, but returns only meta-discussion about *how to file* a feature request).

**Board rule, fourth revision.** Working: Lithium/Khoros, UserVoice, Vanilla, Discourse-style
(`community.monday.com`, `community.pipedrive.com`), `ideas.gohighlevel.com`. Not working: Canny, Aha!,
**Salesforce Experience Cloud**.

### Kills (6)

1. **De minimis / small-parcel customs tooling** — best-dated live forcing function of the run
   (Federal Register 24 Jun 2026 indefinite suspension; OBBBA permanent repeal 1 Jul 2027; EU €150
   threshold gone 1 Jul 2026; $15–25 brokerage per parcel). Dead at the cheap-tier check: **Harmonize
   self-serve AI classifier publicly from $49/mo**, SimplyDuty, **CustomsMobile free**, free USITC/CBP
   CROSS references, Zonos at $2 + 10%, plus a seven-tool "SMB importers under $500K duties" roundup.
   Extends the week-3 HTS kill. Do not re-research customs/duty/landed cost/HTS in any form.
2. **Appraisal software** — cheap tier occupied, forcing function gated behind GSE verification.
3. **monday.com "item lives on multiple boards"** — a textbook refusal whose own result text named
   **seven marketplace apps already filling it**. monday's marketplace is unusually efficient; treat a
   monday refusal as *weak* evidence of opportunity.
4. **GoHighLevel** — real indexed gaps, but all *platform-level* (agency-level API, account switching).
   The missing API **is** the gap, so there is nothing to build against.
5. **Pipedrive product reporting** — quotable refusal, but the thread is **December 2020**. Check
   thread dates before scoring any Pipedrive gap.
6. **Jobber / Housecall Pro** — every result was vendor-comparison and affiliate content. **Fails the
   evidence bar outright.** Comparison roundups are not demand evidence; do not cite them as such.

### New lead recorded: abandoned-extension takeover as a METHOD

Two independent domains with quoted text (Indie Hackers, dev.to): target extensions abandoned **12–24
months ago**, because "the angry 1-star reviews are your pre-built feature roadmap, in the users own
words." Live instances: Fakespot delisted, ReviewMeta offline, uBlock Origin MV2 dead on stable Chrome
since v138. **But the same sources carry the counter-evidence** — "the store gives you no way to message
another extension's users, so the install base almost never moves over directly"; what is inherited is
*search demand*, not users. And the obvious instance is taken (**SureVett launched in 2026 to replace
Fakespot**). Parked, not scored. **Before it earns a row it needs one thing: a named abandoned extension
whose replacement does NOT already exist — i.e. run the cheap-tier check on the replacement, not on the
dead product.** Note this is the third straight week a browser-extension probe failed to yield a row.

### Structural findings worth carrying

- **Every score this project has ever revisited under a fresh check has fallen.** Eleven weeks, and not
  one upward revision to a composite. Either the initial scoring is systematically optimistic — most
  likely on Whitespace, which is scored before the cheap-tier check is exhausted — or markets close
  faster than weekly research can track. **Proposed correction: cap Whitespace at 3 on first scoring,
  and allow 4–5 only after a row has survived one full re-check.** ID 001 would never have reached 16
  under that rule.
- **ID 002 has an expired premise the Stale rule cannot catch.** EU AI Act Article 50 applied
  **2 Aug 2026** — eight weeks ago. The row has sat at 12 since 2026-07-31 as an *upcoming-deadline*
  play. It escapes the Stale rule only by sitting exactly at the 12 threshold. **The staleness rule
  should test premise expiry, not just age and score.**
- **Thirteen backlog rows now carry scores that predate their last real check.** That, not new
  discovery, is where this project's cheapest value currently sits.

### Guidance for next week

1. **Open with re-validation, not discovery.** It has now outperformed discovery two weeks running and
   decisively this week. Priority order: **ID 002** (expired Art. 50 premise — re-score or retire),
   **ID 017** (the new anchor at 15, last checked 2026-09-21), **ID 010** (14, untouched since
   2026-08-10 and never re-checked), **ID 009 / 014** (both 12, New, never checked at all).
2. **Apply the vendor-name-plus-price-token shape to every remaining deferred fact.** It has now resolved
   two of three. Remaining: **AgencyComp's three plan prices** (would confirm ID 021's kill; verdict does
   not depend on it).
3. **Make the deep-dive slot conditional on a 13+ never-dived row.** Otherwise spend it on re-validation.
4. **Adopt the Whitespace cap** (max 3 on first scoring) if it survives a sanity check against IDs 017
   and 010.
5. **Best remaining vein:** Discourse-hosted vendor communities on platforms with *paid* app marketplaces,
   screened for marketplace density first — monday.com showed that a refusal in a dense marketplace is
   worthless, so **check how many apps already serve the gap before researching the gap**. Untried and
   plausibly open: `community.airtable.com`, `community.notion.so`, `community.clickup.com`,
   `community.smartsuite.com`, `discuss.bubble.io`.
6. **Do not re-research** (additions this week): website accessibility in any form (ID 001 closed),
   job-shop quoting (ID 018 closed), CAM/NNN reconciliation (ID 020 closed), customs / duty / landed cost
   / HTS / de minimis, appraisal software, monday.com multi-board, GoHighLevel agency-level gaps, Wix —
   plus everything on the weeks 2–10 lists.
7. **Escalation, eleventh run.** The week-10 position is unchanged and still honest: Mode B is doing more
   of the job than early weeks credited, and prices are no longer the bottleneck. Two things would now
   justify an allowlist entry, in order: **`news.ycombinator.com`** (the Ask HN thread
   [item?id=48045237](https://news.ycombinator.com/item?id=48045237) — hundreds of self-qualified demand
   statements, no Mode B substitute) and **`reddit.com`**, which this week proved is not merely thin under
   Mode B but entirely absent, removing one of the brief's own named priority sources. Previously
   requested hosts remain on file.

---

## 2026-10-05 — Week 12

### Evidence mode: **B** (WebFetch UNAVAILABLE — twelfth consecutive run)

Step 0 run first, before any research. Both control URLs failed identically and immediately:

- `https://example.com` → `{"error_type":"EGRESS_BLOCKED","domain":"example.com","message":"Access to example.com is blocked by the network egress proxy."}`
- `https://en.wikipedia.org/wiki/Main_Page` → same, `domain":"en.wikipedia.org"`

Signature identical to week 11 — a *named* egress-proxy block, not a bare 403. No retries, no curl, no direct HTTP.
**Twelve for twelve. The week-11 position stands: treat Step 0 as a two-call formality and stop expecting it to flip.**

### Honest read on signal quality: discovery 0-for-3, re-validation 4-for-5. The ratio is now the project's central fact.

**Zero new validated ideas — the second consecutive zero.** Fourteen queries. Three discovery veins probed, all three closed, each
by a *different* screen — which is the useful part, because it means the screens are doing work rather than the veins being
randomly bad:

1. **Airtable** — closed by the **marketplace-density screen** (week 11's own recommendation) in ONE query.
2. **Xero customer-PO field** — closed by a **new screen this week, the free-workaround screen**.
3. **2026–27 sunsets** — closed because the forcing functions are either already on file or enterprise-scale.

Meanwhile re-validation moved four scores and resolved the last deferred fact. **Two weeks running, and now three of the last
four, re-validation has returned more than discovery. This is no longer a weekly observation; it is the method.**

### The finding of the run: ID 017 earned its best evidence ever and its score deliberately did NOT rise

This is the most important judgement call this project has made, so it is recorded in full.

`productideas.xero.com` suggestion **44960380** ("Product & services — Create custom (tiered) price lists for contacts") carries
**128 votes**, the official status **"Not in pipeline"** — *"the Inventory team reviewed the idea but does not have development
planned for enabling more extensive Inventory management like this"* — and a **May 2026** comment stating the pain in the product's
own vocabulary: assign a pricing level to Contacts so customers *"don't need to have the item price manually overwritten on every
invoice."* Vendor refusal, vote count, dated live demand, in the vendor's own words. Nothing in twelve weeks is better evidenced.

**And no dimension moved.** Reasoning, because the temptation was real:

- **Demand** was already capped at 5.
- **Whitespace held at 3, not 4.** The one claim that would justify 4 — *"a search through the app store did not find an app that
  offers this feature and integrates with Xero"* — is **single-source and a second query could not confirm it**. Absence of
  evidence is not evidence of absence, and week 11's discipline (allow 4+ only on confirmed whitespace) bites exactly here.
  Separately, the QBO half is being *absorbed by the platform*, which argues down, not up.
- **Monetization held at 4, not 5.** The counter-intuitive reason worth carrying: **the absence of any comparable app means there
  is no observed willingness-to-pay anchor, which is a monetization WEAKNESS.** "Nobody sells this" and "nobody has proven anyone
  pays for this" are the same sentence read two ways. The brief's own yellow-flag rule says so; it applies to scoring too.

**So: twelve weeks, still zero upward composite revisions.** That streak is now strong enough to be a prior, not a curiosity.

**Honesty check that changed the outcome.** I initially read QBO's native **Price Rules** (customer-level targeting, help article
updated 3 Aug 2026) as a new kill — then grepped the backlog and found ID 017's own note *already* recorded it ("still in beta
after years", "Plus/Advanced only", and week 9's line "a native Price Rules would erase the QBO half"). **It was not a new finding.
Rule: grep the row's existing note before reporting any re-check result as new.** This is the second time a grep-first check would
have prevented a wrong conclusion.

### New screen adopted: the free-workaround screen

The Xero customer-PO-number probe looked like the best find of the discovery half and had **three independent primary sources**
including a superb consequence statement — *"no customer will pay an invoice without their purchase order number appearing on an
invoice"* — plus a quotable structural cause (*"Xero doesn't permit custom fields"*). It died at **zero dollars**: the **Reference
field** *"prints on the invoice, and is also searchable"* and the invoice template can simply be **renamed** to say "Purchase Order
Number."

**RULE: before scoring any platform refusal, check whether the vendor's own documented workaround is free AND sufficient.** Second
instance of the pattern (week 6: short-term-rental permits, whose sources' own remedy was *"calendar reminders"*).

**The distinction that keeps ID 017 alive under the same screen, and it is a real one:** its workaround is *recurring labour the
users themselves name as the complaint* (overwrite the price on every invoice, or duplicate every item and break inventory). The
PO-field workaround is a one-time setting. **Free-and-one-time kills; free-and-recurring does not.**

### New evidence class: Flippa / Acquire.com listings. Use it every week.

The brief has named these as priority sources since week 1 and this project had barely used them. They are **unusually well suited
to Mode B** because listing *titles* carry revenue, profit and asking prices — no other channel does that. Two queries produced:
**$3.9K MRR / 77 subs / asking $49,000** for an AI Chrome extension (**≈$50/subscriber/month**, a genuinely useful pricing anchor);
a bulk-downloader extension at **10.5K users / $700/mo profit / zero costs**; an SOP SaaS at **$108K ARR / 66% margins**; and norms
of **2–3.5x ARR / 25–45x MRR** for sub-$10K-MRR micro-SaaS, against **615 acquire.com listings averaging 2.6x TTM revenue**.

**Standing instruction: one listings query per week, and benchmark every deep-dive price point against these figures.** Caveat
recorded in the backlog: these are *asking prices and seller claims*, never verified earnings.

### Channels

- **`community.airtable.com` — WORKS (evidence only).** Returns member *text*, not titles. Produced the strongest single demand
  sentence of the run. **But a dead build target** — miniExtensions ($29/mo) serves the gaps and an alternatives layer exists.
  Keep for adjacent pain; never research Airtable feature gaps.
- **`community.clickup.com` — DEAD.** Zero results from the domain, intercepted by Spotify/Adobe/Wikipedia. Same signature as
  `site:reddit.com` in week 11. Do not retry.
- **`sunsetproof.com` — NEW, keep as a feed.** A live "SaaS Sunset Tracker 2025–2027". Read it instead of running generic sunset
  queries, and note it also forecloses building one.
- **`productideas.xero.com` — reconfirmed as the single best board in this project.** Returns verbatim status text, vote counts and
  dated comments. It alone carried this week's best finding.
- **Dead query shape:** the exact-phrase wish form (`"I wish there was a tool that"` / `"is there a tool that"`) returned **only
  Gumroad template spam and listicles**. Mode B cannot work this shape; stop spending queries on it.

### Deferred facts: the shape is now 3-for-3, and the queue is EMPTY

**AgencyComp resolved** — Pro **$39.95/mo** (500 clients, 1 extra user), Select **$54.95**, Premier **$64.95**, 14-day trial, no
contract. This confirmed ID 021's kill and settled the deep-dive slot in one query.

**The vendor-name-plus-price-token shape has now resolved every fact ever deferred (QuoteBuddy, Kardin/Waltre, AgencyComp) — 3 for
3 — and none of them needed Mode A.** No deferred facts remain. **Never defer a price again without first trying this shape.**

### The deep-dive slot: week 11's prediction came true, and the slot was split

There was **no never-deep-dived row at 13+ anywhere in the backlog** — precisely the structural break week 11 forecast. Handled by
splitting: ID 021 took the slot by rule, the pre-dive check killed it in one query (verdict NO, no build plan), and the real depth
went to **ID 017** as a re-dive, since its 2026-08-31 dive predates the 128-vote status, the May 2026 comment, the 1 Aug 2026 QBO
repricing and the 2 Mar 2026 Xero API repricing. **Recorded as a deliberate, stated deviation from the letter of the brief.**
**Fifth consecutive week the pre-dive check has moved or killed the scheduled target.**

### Structural finding: Xero repriced developer access, and it changes the maths for every Xero idea

Discovered while stress-testing ID 017's biggest risk. Effective **2 March 2026** Xero **retired its 15% App Store revenue share**
for five tiers keyed to connected orgs and data egress: Starter **$0 (5 connections)**, Core **~$22 USD (50 connections, 10 GB)**,
Plus **~$152 (1,000)**, Advanced **~$895 (10,000)**, overage **$2.40 AUD/GB**; premium endpoints require Advanced. Trade press:
*"'All you can eat Xero data buffet' comes to abrupt end."*

**Net read is mixed, not fatal, and the nuance matters:** a flat $22 beats 15% of revenue for a small app, and **the free
5-connection tier makes validation cost literally $0** — ideal for this builder. But there is a hard **$22 → $152 cliff at the
51st customer**, and the platform demonstrated it will reprice unilaterally. **Carry this into every future Xero-app idea.**

### Guidance for next week

1. **Open with re-validation again — it is now the method, not the warm-up.** Priority order: **ID 012** (13, Deep-Dived
   2026-08-17, never re-checked — now the highest row with no fresh check), **ID 006** (13, untouched since 2026-08-03, never
   re-checked), **ID 001** (13, re-checked only once), **ID 020 / 011** (both 12 with verdict NO — confirm, then consider retiring
   rather than re-checking). **ID 010 and ID 014 are now closed; do not re-check them.**
2. **ID 017 is the whole backlog.** Its one soft spot is the **unconfirmed Xero App Store absence**. Spend 2–3 queries trying to
   confirm or refute that *specifically* — name candidate app categories (B2B/wholesale, inventory, pricing) and query the Xero App
   Store directly. If an app is found, ID 017 falls and the backlog has nothing above 13. **That is the single highest-value query
   available next week.**
3. **Run one Flippa/Acquire listings query every week** — new standing item.
4. **Untried from week 11's list:** `community.notion.so`, `community.smartsuite.com`, `discuss.bubble.io`. **Screen marketplace
   density FIRST** — it closed Airtable in one query and would have saved monday.com in week 11.
5. **Apply the free-workaround screen before scoring any platform refusal**, and **grep the row's own note before calling any
   re-check result "new."**
6. **Do not re-research** (additions this week): Prop 65 tooling in any form (ID 010 closed), COI / compliance-document expiry
   tracking (ID 014 closed), Shopify inventory forecasting and reorder planning (ID 009 closed), EU AI Act Article 50 (ID 002
   retired), carrier commission reconciliation (ID 021 closed), Airtable feature gaps, Xero PO-number field, generic software-sunset
   queries, SaaS sunset/price-hike trackers — plus everything on the weeks 2–11 lists.
7. **Escalation, twelfth run.** Position unchanged and still honest: Mode B is carrying this work, prices are not the bottleneck,
   and this week's best finding (a vote count and a vendor status string) came through Mode B cleanly. The two hosts that would
   actually add something remain, in order: **`news.ycombinator.com`** (Ask HN
   [item?id=48045237](https://news.ycombinator.com/item?id=48045237) — hundreds of self-qualified demand statements, no Mode B
   substitute) and **`reddit.com`** (proven absent, not merely thin). A third is now worth naming: **`apps.xero.com`** — the Xero
   App Store — because confirming or refuting one absence claim there would settle the backlog's only live idea. Previously
   requested hosts remain on file.

## 2026-10-12 — Week 13

### Evidence mode: **B** (WebFetch UNAVAILABLE — thirteenth consecutive run), but the FAILURE MODE CHANGED

Step 0 run first, before any research. Both control URLs failed immediately — and **not the way they have failed
for the last two weeks**:

- `https://example.com` → `getaddrinfo ENOTFOUND example.com`
- `https://en.wikipedia.org/wiki/Main_Page` → `getaddrinfo ENOTFOUND en.wikipedia.org`

Weeks 11–12 returned a *named egress-proxy refusal* (`{"error_type":"EGRESS_BLOCKED","domain":...,"message":"Access
to ... is blocked by the network egress proxy."}`). This week there is **no proxy response at all — DNS resolution
itself fails**. Same outcome, different mechanism: last week something answered and said no; this week nothing
resolves. Worth logging because it suggests the block is **infrastructure configuration drift rather than a stable
policy**, so the two-call formality stays cheap and stays worth running. No retries, no curl, no direct HTTP.
**Thirteen for thirteen.**

### Honest read: discovery 0-for-1 (third consecutive zero), re-validation 3-for-3. The ratio held again.

**Zero new validated ideas.** Twelve queries. But the discovery half was not weak this week — it was *decisive*,
and that is a different thing. One vein was worked all the way to a conclusion and closed on a found price.

**Re-validation again returned more than discovery — now four of the last five weeks.** Two scores moved (both
down), one row was strengthened without moving, one dead row was closed out, and one went Stale.

### The finding of the run: the best demand signal this project has ever seen, killed by a $7.50/month competitor

**Xero invoice subtotals / line-item grouping.** On raw demand this beat everything in thirteen weeks:
**353 votes** (ID 017 has 128), status **"Not in pipeline"**, a **13 Apr 2026** reply from Xero's own community
manager, Xero's words *"no foreseeable plans"*, and **four further open requests clustered on the same
capability** — subtotals, combine-and-hide lines, blank-line grouping, hide cost on quotes. It cleared the
free-workaround screen cleanly (Xero's workarounds are *recurring* labour: type the maths yourself, or *"export
the invoice as a PDF and edit it externally"*). The vendor even escalated to *"invoicing tools in the Xero App
Store"* without naming one — the exact ID 017 pattern.

Then **[invoicepolish.com](https://invoicepolish.com/)**: **$90/yr (≈$7.50/mo)** Basic, **$268/yr (≈$22.33/mo)**
Professional, extra orgs $5–6/mo, 7-day trial, no card. **The cheapest incumbent this project has ever found.**

**Three lessons, in order of value:**

1. **Vote counts are not whitespace.** 353 votes measured the *demand* leg perfectly and said nothing about the
   *competition* leg. A high-vote vendor refusal is now proven compatible with a saturated cheap tier. Do not let
   a big number on a feature board shortcut the cheap-tier check again.
2. **The competitor was sitting inside the complaint channel the whole time**, recommended by name in the Xero
   idea threads (apparently by its own developer) — and still took **five queries** to surface, four of which
   were targeted at exactly this niche.
3. Which produced **the rule that cost ID 017 a point** (below).

### ID 017 re-scored DOWN 15 → 14, and the reason generalises beyond this row

Week 12's guidance named one query as the highest-value available: confirm or refute the user claim that no Xero
App Store app does customer-specific price lists. **Done, and it is partly refuted.**
**[Qoblex](https://apps.xero.com/us/app/qoblex)** is on the Xero App Store and its own blog claims B2B wholesale
with *"custom price lists per customer"*. Honest qualification recorded on the row: Qoblex delivers via a *B2B
storefront* rather than auto-applying a contact's price on a Xero invoice, and it is **$99–149/mo**, so the
sub-$50 focused tier is still open and the chasm wedge survives. But the *feature* is no longer absent from the
marketplace, which is what whitespace 3 rested on.

**The second reason is the more important one, and it is a method rule:**

> **RULE: never score Competitive Whitespace 3+ on an absence claim. Require either a named, priced incumbent, or
> a vendor-name-plus-price-token query that came back empty.**

Justification is this week's own evidence: InvoicePolish — live, priced, dedicated — was invisible across four
targeted queries in an adjacent Xero niche. **If deliberate searching misses that, a user's casual "I have been
through the app store and cannot find an app" is near-worthless.** That sentence was load-bearing for ID 017.

**Thirteen weeks, still zero upward composite revisions.** The prior is now very strong.

### ID 012 re-scored DOWN 13 → 12: the gate is worse, and it is a human gate

Re-checked per week 12's priority order. Feasibility 3 → 2. New beyond the thread already on file: GBP API
approval is **per GCP project** and does not transfer; **API keys are rejected outright** (OAuth 2.0 only);
eligibility needs a **verified profile active 60+ days**; *"rejections are common for vague or thin
applications"*; reported waits **4 days to 6 weeks** against a stated 7–10 business days; and the reviews
endpoint still returns *"Service mybusiness.googleapis.com is not available to this consumer"* with a possible
**separate allowlist unresolved**.

**Source-quality caveat stated on the row, not buried:** the forum thread was already cited in week 6, and the new
specifics come from third-party blogs — weaker than a vendor page. The direction is one-way regardless. An opaque
human approval gate that can reject you, and must be re-won per project, is the wrong shape for a non-coder.

### ID 006 strengthened on six new dated obligations — and the composite deliberately did NOT move

This is the second time (after week 12's ID 017) that the project has taken its best new evidence of the run and
declined to raise a score. The reasoning is worth keeping because it is the same shape both times.

**What is new since the 2026-08-03 dive:** NYC's Click-to-Cancel rule live **1 Oct 2026** (DCWP, **$525 / $1,050 /
$3,500** per violation, restitution, each omission possibly separate, **no small-business exemption**, and a
**public complaint portal from day one**); **Virginia 1 Jul 2026**; **Maryland 1 Jun 2026**; **Colorado 16 Feb
2026, extended to B2B**; **Maine 1 Jan 2026**; **Louisiana** summer 2026; FTC **restarted rulemaking** (ANPR
13 Mar 2026). The sources even state the product thesis: *"a cancel flow that satisfies one state can breach
another."*

**Why nothing moved:** the binding constraint was never the forcing function. It is that **Demand 3 rests entirely
on law-firm and enforcement content with zero merchant voices** — and that was attacked head-on this week with a
dedicated HN/Indie Hackers query for founder *"we had to rebuild"* stories, which **returned zero threads from
either domain**. Second independent failed attempt. Whitespace held at 3: no vendor sells a cancel-flow compliance
auditor **at any price** (closest published adjacent tool is **RenewalTracker $49/mo**), which is part whitespace
and part the same yellow flag.

> **A bigger, better-dated, more enforceable obligation on an unproven buyer is still an unproven buyer.**

### METHOD FINDING, and it is the most portable thing in this entry: one `site:` operator per query

Both compound queries this week — `site:community.notion.so OR site:discuss.bubble.io` and
`site:community.waveapps.com OR site:communityhub.sage.com` — **returned zero results from any named domain**,
intercepted by Spotify, Adobe, Qlik, SAP and Wikipedia. That is the **exact interception signature this log has
twice recorded as proof a channel is DEAD** (`site:reddit.com` in week 11, `community.clickup.com` in week 12).

In the same run, **single-`site:` queries worked perfectly**: `site:productideas.xero.com` returned vote counts,
status strings and dated vendor replies; `site:sellercommunity.com` returned seller frustration text.

**Two consequences, and the second one matters more:**

1. **RULE: never put two `site:` operators in one query.**
2. **The interception signature does NOT reliably mean "dead channel" — it can mean "malformed query".** Wave and
   Sage were logged as *productive* in weeks 10–11 and this week's zero is **not** evidence against them; they stay
   on the live list. **Week 11's and week 12's dead-channel verdicts (`reddit.com`, `community.clickup.com`) were
   both reached with single-`site:` queries, so they stand** — but any future dead-channel call must be made on a
   single-`site:` query or it is not a call at all.

### The deep-dive slot: split again, sixth week running the pre-dive check moved the target

By the letter of the brief the slot was **ID 021**'s (12, highest never-deep-dived). Week 12 had already killed it
with a found price (**AgencyComp Pro $39.95/mo**). Deep-diving it would have manufactured a fake deliverable, so
**ID 021 was marked Deep-Dived to close it out** and the real depth went to **ID 006** as a re-dive, on the same
precedent week 12 set with ID 017. Stated as a deliberate deviation in both the report and the history table.

**The structural problem week 11 forecast is now chronic, not episodic:** there has been **no never-deep-dived row
at 13+ for three consecutive weeks**. Expect to split the slot again. The honest framing for next week is that the
deep-dive slot is now effectively a **re-dive slot**, and the selection rule should be stated that way rather than
contorted each week.

### Channels

- **`productideas.xero.com` — reconfirmed, third week running, as the single best channel in this project.** It
  alone produced this week's headline finding, with vote counts, official status strings and a dated vendor reply
  in result text. The `site:`-scoped `"not in pipeline"` sweep is the productive query shape and surfaced a whole
  inventory of refusals (invoice subtotals 353 votes; Analytics Plus cashflow, Not in pipeline 7 Jul 2026; Hubdoc
  contact creation 12 votes, 21 Sep 2026; Practice tools report-template client access 95 votes, declined; AU
  payroll future leave balances). **Mine it again — but screen every hit for a cheap incumbent FIRST this time.**
- **`sellercommunity.com` (Square) — works, but returned nothing dated 2026.** Real long-run frustration text
  (decimal-quantity pricing with *"our workaround is slowing things down, not acceptable for a long term
  solution"* against Square's *"we have no updates to share at this time"*; order notes requested for years;
  two-year wait on service modifiers) — but thread ages ran **689–2,495 days** and the surcharge request has since
  **shipped**. Treat Square hits as needing an expired-premise check before anything else.
- **`community.notion.so` / `discuss.bubble.io` — UNRESOLVED, deliberately not called dead.** Only ever probed
  inside the broken compound query. Retest singly.
- **Flippa — standing weekly query run (run 2).** New anchors on the backlog lead row; the useful one is
  **≈$41/subscriber/month** (local-SEO SaaS, $17,753 MRR / 430 subs), a second independent observation after week
  12's ≈$50/sub/mo that **SMB/agency micro-SaaS ARPU sits ≈$40–50**. That pair priced the ID 006 deep dive.

### Housekeeping

- **ID 023 marked Stale** on the standing rule (first seen 2026-09-21, three weeks, composite 10, no new
  evidence). It was already a negative finding when scored.
- **Report length: ~1,600 words against the ~1,400 target.** Noted rather than hidden. Four trim passes were run;
  the remainder is citation density (every claim carries a link) and the two tables the brief requires. Next week,
  draft the obligations table and the candidate table *first* and write the prose to the remaining budget.

### Guidance for next week

1. **Open with re-validation. It is the method.** Priority order, with the two now-closed rows removed:
   **ID 001** (13, re-checked once, 2026-09-28 — now the stalest 13), then **ID 020** (13, verdict NO — confirm
   and consider **retiring** rather than re-checking; the backlog is accumulating dead rows that still occupy the
   top ten). **Do NOT re-check ID 012, ID 021, ID 010, ID 014, ID 009 or ID 023 — all closed or stale.**
2. **ID 017 is still the whole backlog at 14, and its remaining soft spot has moved.** The app-store absence
   question is now answered (Qoblex exists). The *new* open question is narrower and more valuable: **does Qoblex,
   or anything else, actually apply a contact's price list when raising an invoice inside Xero — or only inside its
   own B2B storefront?** If something does it *in Xero*, ID 017 falls to whitespace 1 and the backlog has nothing
   above 13. Two queries, and name the mechanism, not the product.
3. **Apply the new whitespace rule from the top:** no whitespace 3+ on an absence claim; require a named priced
   incumbent or an empty vendor-name-plus-price query. **Apply the cheap-tier check BEFORE being impressed by a
   vote count** — that is this week's whole lesson.
4. **One `site:` operator per query, always.** And never again call a channel dead off a compound query.
5. **Re-mine `productideas.xero.com` "not in pipeline"** (the inventory above is only partly worked), and
   **retest Wave, Sage, Notion and Bubble singly.**
6. **Run the Flippa/Acquire listings query** (standing item, now 2-for-2 useful).
7. **Restate the deep-dive rule honestly.** Three weeks with no never-deep-dived row above 12 makes it a re-dive
   slot. Proposed rule for next week: *deep-dive the highest-composite row whose dive predates a material change in
   its premise, preferring never-dived rows at equal composite* — and retire NO-verdict rows so they stop holding
   top-ten slots.
8. **Do not re-research** (additions this week): **Xero invoice subtotals / line-item grouping / combine-and-hide
   lines in any form** (InvoicePolish at $7.50/mo), **carrier commission reconciliation** (ID 021 closed),
   **Wave job-costing** (ID 023 stale), plus everything on the weeks 2–12 lists.
9. **Escalation, thirteenth run.** Position unchanged and still honest: Mode B is carrying this work and produced
   both of this week's best findings (a 353-vote vendor refusal, and a competitor's complete price card). The
   bottleneck is **not prices — it is self-qualified demand statements**, which is precisely what the two
   unreachable hosts hold: **`news.ycombinator.com`** (Ask HN
   [item?id=48045237](https://news.ycombinator.com/item?id=48045237)) and **`reddit.com`**. This week supplied a
   sharp illustration: ID 006 is blocked at Demand 3 *solely* because two separate attempts could not reach founder
   voices on HN or Indie Hackers, and no amount of law-firm content substitutes. **`apps.xero.com`** remains third
   and would settle guidance item 2 directly. Previously requested hosts remain on file.

## 2026-10-19 — Week 14

### Evidence mode: **B** (WebFetch UNAVAILABLE — fourteenth consecutive run). Failure signature unchanged from week 13.

Step 0 run first, before any research:

- `https://example.com` → `getaddrinfo ENOTFOUND example.com`
- `https://en.wikipedia.org/wiki/Main_Page` → `getaddrinfo ENOTFOUND en.wikipedia.org`

Identical to week 13: **DNS resolution itself fails, no proxy response at all**. Weeks 11–12 returned a named
`EGRESS_BLOCKED` proxy refusal; weeks 13–14 return nothing. So the drift week 13 hypothesised has **stabilised in
the worse state** — last week's framing ("configuration drift rather than stable policy") should be downgraded: two
identical runs now suggest a stable DNS-level block, not flapping. The two-call formality stays cheap and stays
worth running, but the expectation should no longer be that it will spontaneously fix itself. No retries, no curl,
no direct HTTP. **Fourteen for fourteen.**

### THE MOST IMPORTANT ITEM OF THE RUN IS NOT RESEARCH: week 13 was never pushed.

Discovered while checking git state before any writing. `git status -sb` reported **`## HEAD (no branch)`** — the
repository was in **detached HEAD**, and commit `593f546` ("Week of 2026-10-12: research update") was sitting on it
**orphaned**: not an ancestor of `main`, and `origin/main` still pointed at `c4ddfd7` (2026-10-05). Last week's
entire run — the InvoicePolish finding, the ID 017 and ID 012 re-scores, the one-`site:`-per-query method rule, the
ID 006 re-dive — existed **only as a dangling object inside an ephemeral container**. Had the container been
reclaimed before this run, all of it would have been lost, and week 14 would have silently rebuilt on week 12 state.

**Recovered** with `git merge --ff-only 593f546` (its parent was `main`'s tip, so it fast-forwarded cleanly) and
pushed together with this week's work. Both commits are now on `origin/main`.

> **STANDING RULE, first item of every future run: before committing, verify `git status -sb` shows a real branch,
> and confirm `git merge-base --is-ancestor <last week's commit> main`. A commit is not a save; a push is.**

This also explains nothing about the research and should not be allowed to flatter it: the week-13 entry was
recovered intact, so the accumulated memory is whole.

### Honest read: discovery 1-for-1, re-validation 2-for-2. Both halves produced, which has not happened in a month.

**One new validated idea (ID 024, composite 11)** — the first new row in four weeks, after three consecutive
zero-discovery runs. **Two downward re-scores**, both well-evidenced, both on rows week 13 named by priority.
**One row retired.** **Fourteen weeks, still zero upward composite revisions**, and the backlog ceiling has fallen
from 14 to **13**.

### The finding of the run: the competitor was hiding in the complaint channel. Again.

Week 13's headline lesson was that InvoicePortal/InvoicePolish — live, priced, dedicated — sat invisible across
four targeted queries *and was being recommended inside the Xero complaint threads themselves*. **It happened
again, on the project's top row, in the same channel.**

Week 13's guidance named one question as the highest-value query available: does Qoblex, or anything else,
actually apply a contact's price list when raising an invoice *inside* Xero? The answer arrived with a passenger.
A developer has posted in the Xero idea thread that they built *"an app that offers a customer price list
solution, allowing users to build and manage price lists for different customers and use these to create invoices
in Xero"* and is recruiting **beta testers** at **oceanpricing.com**
([user page](https://productideas.xero.com/users/6468051653-mark-shields)). That is **ID 017's product, by name**,
built by exactly the solo-builder profile this project writes for.

**ID 017 re-scored DOWN 14 → 13.** Whitespace 2 → 1. Ocean Pricing is **unpriced and in beta**, so this is a
weaker kill than InvoicePolish's complete price card — two dedicated searches for its pricing came back empty —
but a dedicated direct entrant already recruiting the exact buyer pool is not whitespace. The mechanism question
also resolved cleanly and in ID 017's favour on the *feature* axis: **Qoblex** keeps price lists in its own B2B
storefront and *syncs* invoices to Xero (**$99/mo**, Xero listing), and **Upstock** likewise uses *"your price
lists in Upstock"* when **it** creates the invoice. So nothing yet applies a contact price list natively on a
Xero-raised invoice — but something dedicated is now being built to, which is the point.

**Demand simultaneously strengthened and could not move**, being already capped at 5: a **second independent Xero
thread** ([46911148](https://productideas.xero.com/forums/939198-for-small-businesses/suggestions/46911148-invoice-ability-to-add-a-price-list-to-a-custome),
7 votes) states the exact mechanism — pricing *"automatically added when invoicing"* — and a commenter notes
*"Zoho, Sage, Freshbooks, and Quickbooks they all have the function"*, confirming Xero as the lone outlier. This
is the **third** time in three weeks that the run's best new evidence has been recorded without raising a score.
That is now a pattern worth naming: **this project's rows are demand-saturated and whitespace-starved.** Finding
more demand is cheap and changes nothing; the only score that moves is whitespace, and it only ever moves down.

### ID 001 re-scored DOWN 13 → 12: a free tier is a harder kill than a cheap one

Re-checked as the stalest 13, per week 13's priority order. Monetization 3 → 2. The *honest-scanner* half that
survived the 2026-09-28 collapse **is now given away**. **AccessRadar** scans WCAG 2.1, returns a score and a
prioritised fix list, re-scans weekly with email alerts, uses **no overlay**, makes no full-compliance claim, and
has a **free plan** — ID 001's MVP *and* its stated differentiator, at zero. Alongside it: **HewnScan** (free, 26
deterministic checks, and it *traces each violation to the third-party app that caused it*), **AccessKit**
(launched 28 Jul 2026, free), **Accessify AI** (free, WCAG 2.2 AA, AI code fixes), **WCAG Guard** (launched Feb
2026, Agency **$189/mo**), **Accessibility Manager Pro $9.99/mo** — against **67+ accessibility apps** on the
store, per TestParty, which was cited in this row's *original* week-1 evidence and now publishes the roundup.

> **A cheap incumbent sets a price you must beat. A free incumbent removes the price entirely.** ID 024 and ID 001
> are now both anchored at $0, and neither is a problem a better product solves.

### ID 024 — the new row, and why it scores 11 rather than 14

**Back-in-stock waitlist + reorder-demand report for Square Online.** Found by accident: the dead
`site:forum.squarespace.com` probe was intercepted by **Square's** boards, which is where the thread was.

It carries the **freshest demand signal this project has ever recorded** — a request **27 days old** stating the
feature *"has been a feature request from countless users for many years and it's still being ignored"* — against
Square's own *"not yet available for Square Online in any of our markets"*, six-plus separate request threads, a
moderator's *"no update or ETA"*, a seller threatening to leave the platform, and a Square-run *"Feature Request
Highlight"* on this very request. It **passes the week-9 Square expired-premise rule** decisively: week 13 found
Square threads aged 689–2,495 days; this one is 27.

**And it still only scores 11, for three reasons worth recording separately:**

1. **Demand capped at 4, not 5, on source independence.** `sellercommunity.com` and `community.squareup.com` are
   **both Square-operated**. The brief's two-different-domains letter is met; its spirit is not. **New rule: count
   domains, but score *organisations*.** Had this standard been applied earlier it would have changed nothing —
   but it should be applied from here.
2. **Monetization 2 — the binding constraint, verified not assumed.** The comparable Shopify category is
   commoditised at **$0–9/mo**: free tiers at 100 emails/mo from GrootApps and Crawlapps, Zooomy **Pro $5.99**,
   Restocked **Pro $9**, Digismoothie from **$14.99**, Amp **$19/$49/$99** — and **Restockify has already shut
   down** in the category. Independently corroborated by this week's Flippa finding (below): plugin-class products
   earn **≈$3.31/subscriber/month**.
3. **Whitespace 2 under the week-13 rule.** No Square-compatible incumbent surfaced across two dedicated extended
   hunts and every mature competitor is Shopify-locked — a real gap — but the rule forbids 3+ on an absence claim,
   and a Zapier pair page naming a "Back In Stock - Restock Alerts" + Square connection exists (probably
   auto-generated for the Shopify app, but it is a named product and the rule does not permit optimism).

**The deep-dive slot went to it by rule, and the four-week "re-dive slot" problem has broken.** After retiring ID
020, the backlog held nine rows at 12–13 **all already deep-dived**, and a ten-way tie at 11 in which ID 024 was
the only non-Stale row. Unlike ID 021 in weeks 12–13, diving it was **not** padding: no competitor serves Square at
all, so a builder could genuinely be first on the platform, and the dive's job was to state plainly what the found
prices imply — a **$12/mo ceiling with a free 50-alert tier**. Headline risk recorded: **Square shipped preorders
for sold-out items on 24 September 2026**, the same merchant problem from the other direction.

### Negative finding worth as much as the positive one: HubSpot calculated line items

The strongest *raw* demand of the discovery half, dead inside an hour because the cheap-tier check ran **first**
(week 13's whole lesson, applied). ["Calculated properties for Products"](https://community.hubspot.com/t5/HubSpot-Ideas/Calculated-properties-for-Products/idc-p/998663):
**98 replies**, users calculating *"by hand before entering them, which invites errors"*, one saying the gap *"is
the main reason they don't use HubSpot for quoting"*, another reporting the feature *"had been in planning for two
years without reaching beta"*. Killed on three counts: **Quotivity** sells Calculated Pricing on its Enterprise
plan (named incumbent); HubSpot **shipped custom line-item properties in February 2026** (vendor filling the gap);
and the gap is a **paid-tier gate** — Revenue Hub Professional **$95/mo**, Enterprise **$140/mo** — so the buyer's
alternative is HubSpot's own upsell, which no third party undercuts. Feasibility fails independently: `calculated`
cannot apply to Price fields, the documented route is the API, and *"the Quote builder can overwrite those edits on
autosave"*. **Recorded as a lead, deliberately not scored**, per week 13's instruction to stop accumulating dead rows.

### METHOD FINDINGS, in order of portability

1. **Query the feature on some boards, the status string on others.** On Xero, `site:` + `"not in pipeline"` is the
   productive shape. **On HubSpot it returned almost nothing, while a feature-name query returned everything** —
   reply counts, vote figures, verbatim complaints, dated staff updates. Match the query shape to the board.
2. **RULE REFINED — a single-`site:` zero is necessary but no longer sufficient for a dead-channel verdict.**
   `community.waveapps.com` returned a clean single-`site:` zero this week, which by week 13's letter is a valid
   kill — but weeks 10–11 recorded Wave as the strongest new channel since `biggerpockets.com`, returning verbatim
   staff refusals. A channel cannot be both. The likely cause is **query-shape sensitivity, exactly as with
   HubSpot**. A dead-channel call now additionally requires that the query shape be one the domain has previously
   answered, or that two different shapes both return zero.
3. **Count domains, score organisations** (from ID 024, above).
4. **One `site:` operator per query** — week 13's rule held up; every single-`site:` query this week behaved
   predictably.

### Channels

- **`community.hubspot.com` — NEW and the best channel win since `productideas.xero.com`.** Indexed down to
  individual `idc-p` comment permalinks, returns reply counts and dated staff updates, and sits on a platform with
  a large **paid** marketplace and buyers already paying $95–140/mo. Unworked inventory visible: "Cloning a Deal"
  (830), CC/BCC (298), more calculated-property functions, BCC email logging. **Mine it with feature-name queries.**
- **`community.squareup.com` / `sellercommunity.com` — upgraded.** Week 13 warned Square hits needed an
  expired-premise check; this week the board produced a **27-day-old** complaint and a current vendor status line.
  Square's `Feature-Requests` sub-board and release notes are both indexed and should be read together.
- **`community.notion.so` and `forum.squarespace.com` — both CHANNEL DEAD**, both calls made on single-`site:`
  queries. Notion moves from UNRESOLVED to DEAD. **`discuss.bubble.io` remains unresolved and untested.**
- **`ideas.gohighlevel.com` — barely indexed.** Two site-scoped queries returned exactly one board page (196-vote
  Feefo request, 13 May 2025, Canny). Not dead, not minable at Mode B cost. Deprioritise.
- **BigCommerce — no indexed community feature-request board found at all.** The thin-marketplace theory that
  produced ID 024 did not transfer here.
- **Flippa — standing weekly query (run 3), and it produced a genuine new pricing law.** A WordPress
  form-builder↔CRM bridge plugin at **$3,285 MRR / 992 subscribers / asking $90,570** = **≈$3.31/sub/month**,
  against the **≈$41–50/sub/mo** recorded in weeks 12–13 for SMB/agency SaaS. **The distribution channel sets the
  ARPU ceiling, not the product's quality** — plugin/marketplace-distributed tools price at $3–5/sub/mo, direct-sold
  SMB/agency SaaS at $40–50. This independently priced ID 024. Also a caution: a listing cut **$350K → $150K
  (−57%)**; asking prices here are aspirational and are not valuation evidence on their own.

### Housekeeping

- **ID 020 RETIRED** (CAM/NNN reconciliation, composite 13, deep-dived 2026-09-28 verdict NO against six-plus
  competitors spanning $45–299/mo). Moved to a **new `## Retired Rows` section** so closed-out rows stop occupying
  top-ten slots, per week 13's guidance. Score frozen; no further re-checks. **ID 021 (12, verdict NO) is the next
  retirement candidate** and should go next week unless something changes.
- **No new Stale marks this week.** The only row reaching three weeks was ID 024's cohort (new), and nothing else
  crossed the threshold with a composite below 12 that was not already Stale.
- **Report length: 1,400 words, exactly on the ~1,400 target — the first time in three weeks it has not overrun.**
  Week 13's fix worked: the three tables were drafted first and the prose written to the remaining budget. Keep
  doing that.

### Guidance for next week

1. **Open with the git check, not with research.** `git status -sb` must show a branch; confirm last week's commit
   is an ancestor of `main`. This cost nothing to fix this week and would have cost everything next week.
2. **Mine `community.hubspot.com` with feature-name queries.** It is the best new channel in five weeks and is
   barely touched. Start with the high-vote inventory listed above, and run the **cheap-tier + tier-gate check
   first** — HubSpot's own $95→$140 upsell path killed this week's candidate and will kill most others, so check
   whether the missing feature is simply gated behind Enterprise before spending more queries.
3. **Re-validation priority order:** **ID 006** (13, re-dived 2026-10-12 — now the stalest live 13, and its
   Demand-3 ceiling rests on zero merchant voices, which is the one thing Mode B has twice failed to fix), then
   **ID 012** (12) only if something external changed. **Do NOT re-check ID 001** (closed, free tiers — the row
   says so), **ID 017** (just re-scored), or anything Stale or Retired.
4. **ID 024's two open questions, both cheap and both decisive.** (a) Does Square Online's embed block allow
   **per-product** widget injection, or only page-level widgets? Feasibility 3 rests on this and a single help-page
   query may settle it. (b) Does the **24 Sept 2026 preorder release** cover Square **Online**, or only POS/KDS? If
   it covers Online, the premise is substantially eroded and ID 024 should fall.
5. **Retest `community.waveapps.com` once with a feature-name query** (per method finding 2) before any verdict,
   and **test `discuss.bubble.io` singly** — the last genuinely untested channel on week 11's list.
6. **Run the Flippa/Acquire listings query** (standing item, now 3-for-3 useful).
7. **Expect to retire, not to add.** Nine rows sit at 12–13 and every one is deep-dived; the ceiling has fallen
   14 → 13 and the project has **never** revised a composite upward in fourteen runs. The honest posture is that
   this backlog's job is now **narrowing to the least-dead row**, and the deep-dive slot should keep going to new
   rows like ID 024 rather than re-diving the top.
8. **Do not re-research** (additions this week): **HubSpot calculated line-item / product properties for quoting**
   (Quotivity + Feb 2026 vendor ship + $95/$140 tier gate), **Chrome MV2-removal refugee tooling** (consumer
   population, replacement roundups already exist), **BigCommerce feature gaps** (no indexed board), **Shopify
   accessibility scanning in any form** (ID 001, free tiers), plus everything on the weeks 2–13 lists.
9. **Escalation, fourteenth run.** Position unchanged and still honest: Mode B produced every finding above,
   including the project's freshest demand signal and two well-evidenced re-scores. The bottleneck remains
   **self-qualified demand statements from founders and merchants**, which is what the unreachable hosts hold:
   **`news.ycombinator.com`** (Ask HN [item?id=48045237](https://news.ycombinator.com/item?id=48045237)) and
   **`reddit.com`**. ID 006 is *still* stuck at Demand 3 solely for want of founder voices on HN or Indie Hackers —
   now three failed attempts across three runs. **`apps.xero.com`** stays third: it would settle whether anything
   on the marketplace applies a contact price list natively, which is the last open question on the backlog's top
   row. Previously requested hosts remain on file.

---

## 2026-10-26 — Week 15

### STEP 0 — WebFetch UNAVAILABLE. **Mode B**, fifteenth consecutive run — but the failure mode CHANGED, and that is worth recording.

Both probes failed instantly: `https://example.com` and `https://en.wikipedia.org/wiki/Main_Page` each returned
**`getaddrinfo ENOTFOUND`** — a **DNS resolution failure**, not the **403** that every prior run logged. Weeks 2–14
recorded a network egress *allowlist* rejecting hosts at the proxy; this is name resolution failing before any
policy decision is reached. Per the brief I did not retry, did not attempt curl, and switched entirely to Mode B.

**Infrastructure history is now: blocked in all 15 runs, but by two distinct mechanisms.** Whether this is a
different block or the same one surfacing differently, it is not intermittent and it is not improving. Re-check
fresh next week as always.

### Git check ran first, per week 14's standing rule, and came back clean.

`git status -sb` showed **`## main...origin/main`** (a real branch, in sync), and
`git merge-base --is-ancestor 8ab01aa main` confirmed **week 14's commit is an ancestor of `main`**, with
`origin/main` and `main` both at `8ab01aa`. No detached-HEAD recurrence. The rule cost one command and should
stay first in every run.

### Honest read: zero new validated ideas, two well-evidenced downward re-scores, one row retired, and the
### largest batch of channel findings the project has produced. **Fifteen runs, still zero upward revisions.**

The discovery half **failed** — eleven candidate channels probed, seven dead, and the one candidate that cleared
the evidence bar was killed by its own feasibility check inside the same session. The re-validation half
**delivered 2-for-2**, both on the rows week 14 named by priority. **The backlog ceiling holds at 13 and the
count of live 13s has fallen to one (ID 017).**

### The pattern completed itself: for the fourth consecutive week, the competitor was in the complaint channel.

Weeks 12–14 each ended with the same shape — InvoicePolish inside the Xero threads, Ocean Pricing inside the Xero
threads, and now this. **ID 006 re-scored DOWN 13 → 12**, Whitespace 3 → 2. The query was aimed at *raising* the
row's Demand score and it returned the kill instead: **CancelCheck**, an Indie Hackers founder profile dated
**September 2026**, offering **free state auto-renewal compliance scans for subscription businesses** and
recruiting early users. That is ID 006's scanning wedge, at zero, built by this project's exact reader profile.
Chargebee's free **Click-to-Cancel Compliance Hub** with a per-framework status tracker occupies the same
top-of-funnel. Monetization deliberately **held at 3** — the free entrant takes the scan, not the recurring
evidence-archive half that was always the paid thesis.

> **The rule now has four independent confirmations and should be promoted to a method step, not a lesson:
> query the complaint channel for the competitor BEFORE scoring whitespace. It is where direct entrants are
> found, because that is where they recruit.**

### The most important finding of the run is an access finding, and it closes a question rather than opening one.

**`indiehackers.com` IS REACHABLE.** Weeks 12–14 escalated three times that the bottleneck was *self-qualified
demand statements from founders*, held by the unreachable `news.ycombinator.com` and `reddit.com`. Indie Hackers
is named in the brief as a priority source and had **never been tested site-scoped**. It works, and returns body
text, not just titles.

**And it did not fix ID 006.** Queried directly for the row whose Demand-3 ceiling has failed five runs running,
it returned founders *selling* churn and cancel-flow tools and **zero subscription operators describing
compliance pain in their own words**.

> **Three weeks of escalation attributed that ceiling to access. Access was not the cause.** Indie Hackers is a
> channel of **sellers, not buyers** — excellent for build-in-public, ARPU and pricing data, and for finding
> direct competitors early; useless for buyer-voice complaints. **ID 006's demand is not there in the voice the
> row needs. Do not spend a sixth run on it.**

### ID 024 re-scored DOWN 11 → 10: both of week 14's "cheap and decisive" questions answered, both against it.

Feasibility 3 → 2. Week 14 called these questions cheap; they cost one query batch and settled the row.

1. **The embed mechanism is the binding constraint.** Square's help article 6899 states that embedding external
   content **requires Square Online Plus or Premium** — every prospect must already be paying Square. Embeds are
   **page-level** (Website → Edit site); **product pages are not documented as supported**. And a seller on
   Square's own board reports embed code of about **209 characters rendering blank**, with Square phone support
   saying **the code was too long**, shorter embeds working, and the seller sent to the Ideas board to ask for a
   higher limit. Square adds that it is *"unable to assist with custom code of any kind."* **A per-product
   back-in-stock widget cannot live in a page-level box that broke at ~209 characters.**
2. **Premise partially eroded, not destroyed — and the distinction is real.** Square Online preorders are live
   (help article 8285) and also gated to Plus/Premium, but cover items **not yet available**, sold against a
   future date range (24h–365d), **pickup or local delivery only**. That is "sell it before it arrives," not
   "tell me when the sold-out thing is back." **How sold-out items interact with preorders is undocumented and
   stays unresolved.** Demand holds at 4.

### The one candidate that cleared the evidence bar, and why it is a lead and not a row.

**BAS/GST lodgement snapshot + post-lodgement drift detection for Xero.** Demand was the best of the run:
verbatim, audit-grade, across **five organisations** — *"no tracking or record of an amendment in Xero"*; after
lodging, GST account balances *"no longer agree to the BAS that was lodged"* with users needing *"full
transaction support for the BAS lodged"*; the NZ **Publish** function **removed** from the new GST report at
**188 votes** and parked **Not in Pipeline**; final GST reports *reverting to draft with no way to identify who
made the change*; plus an accounting firm's KB, a Xero consultancy's pre-lodgement advice, and a forum workaround.

**Killed three ways, any one sufficient**, and recorded as a resolved-negative lead per the weeks 13–14 rule
against accumulating dead rows:

1. **Feasibility, near-hard-stop.** XBert's own help article states **Xero does not expose the lodged statement
   through its API**, so XBert *recalculates BAS labels from the ledger*. The product cannot read the lodged
   figures; it would have to reimplement AU BAS label logic well enough to survive an **ATO audit**.
2. **A dedicated priced incumbent owns the buyer and channel.** **XBert**: Xero/MYOB/QBO, **Australia-only**
   (this row's exact region lock), **A$8.40–A$118.80 per client/month** plus **A$34.80/user/month**.
3. **The competitor ships it natively.** **QuickBooks Online** lets you *mark a BAS as lodged*, surfaces later
   changes as **prior-period adjustments** with an **audit report of affected transactions**, and has a **GST
   Amendments report**. Table stakes at the rival means Xero is likeliest to close it. Compounding: Xero
   **already has Published Reports**, so the snapshot half is native, and the workaround costs **$0**.

### METHOD FINDINGS, in order of portability

1. **`discuss.bubble.io` DOES NOT EXIST — the real host is `forum.bubble.io`.** Weeks 11–14 carried it as "the
   last genuinely untested channel," deferred four times. The hostname was a typo. **RULE: verify a hostname
   resolves to real content before calling a channel dead; a zero from a non-existent host is not a finding.**
   `forum.bubble.io` is live and rich (dated 2026 threads, verbatim complaints, an Idea Board whose *"top
   upvoted idea is from 2020 with 1036 upvotes asking for a PDF generator"*) — **but the marketplace screen
   kills it as a build target in one query: Zeroqode alone publishes ~871–873 plugins.** Demand channel only,
   same standing as Airtable.
2. **Query the complaint channel for the competitor before scoring whitespace** (four confirmations — above).
3. **`capterra.com` review pages work under Mode B — but query products, not phrases.** Found accidentally when
   a dead `site:lawnsite.com` query was intercepted by Capterra, which returned **verbatim, dated, star-rated**
   text (a 2023 one-star LawnPro review whose messaging feature *sent clients repeated copies of the same text*;
   a user wishing it worked with **desktop** QuickBooks). Targeted exact-phrase Capterra queries returned
   nothing. First confirmation that the brief's priority 1–2 star source is usable here.
4. **A working forum does not vouch for its network — the VerticalScope sibling theory is dead.**
   `contractortalk.com` works, so `electriciantalk.com`, `plumbingzone.com` and `painttalk.com` were probed on
   the assumption of shared indexing. **All three returned zero from domain.**
5. **One `site:` per query** — week 13's rule, still holding at 4-for-4 runs.

### Channels

- **`indiehackers.com` — NEW, LIVE, and the best channel win of the project.** Sellers not buyers; see above.
- **`forum.bubble.io` — LIVE** (correct hostname). Demand/method only; marketplace-saturated as a build target.
- **`thetruckersreport.com` — NEW and LIVE.** Returns real forum text. It also produced and killed its own idea
  in one breath: IFTA mileage/fuel tracking, where the forum's own recommended answer is *"a simple spread
  sheet... you can use a notebook too"* from users who passed audits on it, with an Etsy Excel tracker and
  TruckingOffice as paid options. **The free incumbent here is the one buyers recommend to each other.**
- **`capterra.com` — NEW source class.** Query by product name.
- **DEAD this week (zero from domain):** `lawnsite.com`, `community.gusto.com`, `troublefreepool.com`,
  `hvac-talk.com`, `electriciantalk.com`, `plumbingzone.com`, `painttalk.com`. **`dentaltown.com`** returns
  blog/channel posts only, no forum content — thin, treat as dead.
- **`community.waveapps.com` — NOW CALLED DEAD**, and the call is valid under week 14's refined rule. A
  feature-name query (`recurring invoice feature request`) returned **zero from the domain**, a second query
  shape after week 14's refusal-vocabulary zero. Two shapes, two zeros. The weeks 10–11 "strongest new channel"
  verdict cannot be reconciled with this and is superseded.
- **`community.hubspot.com`** — mechanically productive (indexed to `idc-p` comment permalinks, returns dated
  staff roadmap replies) but its inventory keeps landing on HubSpot's own upsell or its own roadmap. Week 14's
  tier-gate warning held; see the three-kill lead row. **Deprioritise relative to its week-14 billing.**
- **`productideas.xero.com`** — still the best board in the project. Produced the week's only bar-clearing
  candidate plus: granular CIS tracking (65 votes, *"isn't on the foreseeable roadmap"*), leave balances in days
  (32, Not in Pipeline), Inland Revenue transfers (36, Not in pipeline), and a **vendor-fills-gap** datum — the
  254-vote *simple accounts tax solution* answered by **Xero shipping a paid annual add-on from August 2026**.

### Housekeeping

- **ID 021 RETIRED** (carrier commission reconciliation, composite 12, verdict NO), per week 14's standing
  nomination. Moved to `## Retired Rows`; score frozen. **Next retirement candidate: ID 010 or ID 018** — both
  12, both deep-dived, both notes reading flat do-not-build.
- **No new Stale marks.** Nothing crossed three weeks with a composite below 12 that was not already Stale;
  ID 024 is one week old.
- **NO DEEP DIVE, and this is the first run to use the brief's skip provision.** After retiring ID 021, **every
  non-deep-dived row sits at 11 or below, is Stale, and is already a recorded do-not-build**, while the whole
  live top (017 at 13; 006, 001, 012, 010, 018, 003, 011 at 12) is fully deep-dived. The choice was a nine-way
  tie among Stale do-not-builds or a re-dive week 14 explicitly ruled out. **Reasoning written into the Deep
  Dive History rather than padding the slot.**
- **Report length: ~1,340 words**, inside the ~1,400 target. Tables drafted first, prose to the remaining
  budget — the week-13 fix, now 3-for-3.

### Guidance for next week

1. **Git check first.** `git status -sb` must show a branch; confirm this week's commit is an ancestor of `main`.
2. **Promote the competitor-hunt to a method step, before scoring.** For any candidate, query its complaint
   channel *for the competitor* first. Four for four. It would have saved most of weeks 12–15.
3. **Re-validation priority order:** **ID 017** (13, the last live 13 — check whether **Ocean Pricing** has
   published pricing or left beta, which would take Whitespace to a hard 1), then **ID 012** (12) only if
   something external changed. **Do NOT re-check ID 006** (closed — five failed demand runs, free entrant),
   **ID 024** (just re-scored), **ID 001** (closed, free tiers), or anything Stale or Retired.
4. **Mine `indiehackers.com` properly — but for the right thing.** It is a seller channel. Use it for (a) finding
   direct competitors to any candidate *before* scoring, (b) real ARPU/pricing data, (c) `$X/mo` build-in-public
   posts that benchmark monetization. **Do not query it for buyer complaints.** Untried shapes worth one query
   each: `site:indiehackers.com "churn"`, `"pricing"`, `"my first paying customer"`.
5. **Test the remaining untried channels singly, hostnames verified first:** `community.smartsuite.com`,
   `community.godaddy.com`, `communityhub.sage.com` (cloud products only — the Sage 50 32-bit SDK is a
   feasibility 2). And **`capterra.com` by product name** against any candidate's named incumbents.
6. **Run the Flippa/Acquire anchors query** (standing item, 4-for-4 useful).
7. **The structural read, stated for the record at fifteen runs.** The ceiling has fallen 14 → 13 and there is
   now **exactly one live 13**. Fifteen runs, **zero upward composite revisions**, and the last four weeks have
   produced one new row between them. The method is working — it generates reliable, well-evidenced *negative*
   findings fast, and this week it correctly killed a bar-clearing candidate in one session. **What is exhausted
   is the search space, not the method: vendor-feature-board gaps in SMB SaaS are systematically occupied,
   because the same boards that reveal the gap also recruit the founders who fill it.** The honest posture is
   that this backlog's remaining job is narrowing to the least-dead row. **If the next run also produces zero
   new rows, the recommendation is to change the search space — not the query shapes.** Candidate pivots worth
   one run each: non-English-language SMB platform gaps; *offline-first* trades where the buyer has no board at
   all (reached only via Capterra reviews); and buying rather than building (the Chrome-extension and
   Microns.io/TrustMRR routes), which the brief's no-large-capital constraint currently excludes.
8. **Do not re-research** (additions this week): **Xero BAS/GST lodgement snapshot & drift detection** (XBert
   priced + no API for the lodged statement + QBO ships it natively), **HubSpot BCC/email logging** (vendor in
   beta), **Square custom reporting** (Square ships custom reports; advanced reporting is a Plus/Premium tier
   gate), **Jobber↔QuickBooks sync repair** (Jobber documents every fix; sync gated to Connect ~$139/mo),
   **owner-operator IFTA tracking** (spreadsheet/notebook is the buyers' own recommended answer), **Bubble as a
   build target** (~871 Zeroqode plugins), plus everything on the weeks 2–14 lists.
9. **Escalation, fifteenth run — and it is now a narrower ask than before.** Mode B produced every finding above,
   including two well-evidenced re-scores and a three-way kill of a bar-clearing candidate. **One prior
   escalation is formally withdrawn:** founder-voice access was the stated bottleneck for three runs, and
   `indiehackers.com` turning out to be reachable proved that diagnosis wrong — the demand was absent, not
   hidden. What remains genuinely unreachable and still worth requesting: **`reddit.com`** and
   **`news.ycombinator.com`** for *buyer*-side complaints (the voice Indie Hackers does not carry), and
   **`apps.xero.com`**, which would settle whether anything on the marketplace applies a contact price list
   natively — still the last open question on ID 017, the backlog's only remaining live 13. Previously requested
   hosts remain on file.

---

## 2026-11-02 — Week 16

### STEP 0 — WebFetch UNAVAILABLE. **Mode B**, sixteenth consecutive run; failure mode unchanged from week 15.

Both probes failed instantly: `https://example.com` and `https://en.wikipedia.org/wiki/Main_Page` each returned
**`getaddrinfo ENOTFOUND`** — DNS resolution failure, the same mechanism week 15 first recorded, not the 403 of
weeks 2–14. Per the brief I did not retry, did not attempt curl, and switched entirely to Mode B.

**Infrastructure history: blocked in all 16 runs, by two distinct mechanisms — 403 at the proxy (weeks 2–14),
DNS non-resolution (weeks 15–16).** The DNS form has now held two runs, so it is the current steady state, not a
blip. Still not intermittent, still not improving.

### Git check ran first, per week 14's standing rule, and came back clean.

`git status -sb` showed **`## main...origin/main`**, and `git merge-base --is-ancestor 1a1083b main` confirmed
week 15's commit is an ancestor of `main`, with both refs at `1a1083b`. One command, keep it first.

### Honest read: **the ceiling moved UP for the first time in 16 runs.** One new row at composite 14, one
### bar-clearing candidate killed in-session, one recorded as a resolved-negative lead, one retirement.

Sixteen runs of monotonic decline (14 → 13) broke this week. **ID 025 — Xero Payroll leave-liability provision
report + one-click journal — scored 14 and took the deep-dive slot by rule, no tie.** This is the first *upward*
composite movement the project has recorded. It should be read with the hedge attached: **the row's Whitespace 3
rests on `apps.xero.com` being unreachable**, so "no direct competitor" is absence of evidence, not a marketplace
read. If Mode A ever returns, this row is the first thing to re-score.

### The competitor-hunt method step fired for the SIXTH time — and produced its first *favourable* nuance.

Weeks 12–15 ended four times with the competitor sitting inside the complaint channel. It happened again, and
then turned: the author of the *"Australian Leave Liability Playbook"* — the single best demand document found
for ID 025 — **is the competitor. Finlert sells LeaveCal** (£10/£14/£20 per month by headcount band on the Xero
App Store UK; AUD $15/mo for 10 members on its own site; price rise 1 Aug 2025).

> **But LeaveCal's own FAQ says it *"will never retrieve any of your invoice, payment or salary data"* — and
> valuing a leave liability requires salary data. The incumbent publicly disclaims the data the wedge needs.**
> This is the only time in 16 runs the competitor hunt has found a competitor and left the wedge standing.
> **It is a privacy promise, not a moat** — adding salary scope is a product decision. Named as the dive's
> single biggest risk alongside the unverified marketplace.

**The method step is now 6-for-6 and should stay a pre-scoring step permanently.** It also produced the run's
cheapest kill ever: one query ended the bank-statement-converter candidate (below).

### The fastest kill the project has produced — one query, a 304-vote board gap, dead.

**Bank statement PDF → CSV for Xero/Hubdoc.** Demand looked excellent: *Hubdoc – Convert bank statement to csv*
at **304 votes**, **Not in pipeline June 2026**, Xero saying there *"isn't any work planned for this idea"*, and
Xero genuinely accepts CSV/OFX/QIF/QFX but **not PDF**. The competitor hunt returned nine-plus priced rivals —
**$4.50/100 pages**, **$5/mo for 3,000 pages**, $15–29/mo, €49/mo, $79/mo — **plus free tiers** (StatementBridge
*"free — 10 pages/month"*; a rival branded *"Free Bank Statement Converter… CSV & Xero"*). Whitespace 1.

> **RULE, now explicit: a high vote count on a vendor board is a demand signal and nothing else. It says
> nothing about whether the gap is filled off-platform.** 304 votes with a $4.50 floor and a free tier is not
> an opportunity. Hunt the competitor before letting a vote count raise your expectations.

### Week 15's recommended search-space pivot was run and **FAILED** — stated plainly so it is not retried blind.

Week 15's structural read said to change the search space, not the query shapes. Both named pivots were run:

1. **Offline-first trades (via Capterra) — same wall, different vertical.** Dumpster/roll-off hauling returned
   a dense priced field *with free incumbents*: Roll-Off Amigo *"free forever for owner-operators"*, Dumpster
   Controls *"free for a whole team, drivers included"*, Dumpster Rental Systems $79.95/mo, Bin Boss and DSQ
   Hauler $99/mo, QuoteIQ from $29.99/mo, ServiceCore ~$200/mo. Towing the same: TowBook ~$209/$319 against
   TowMarX $19–79/mo + $3/job. **The free-incumbent pattern is not a property of vendor-board verticals — it is
   the trades-software market generally.** The pivot does not escape the wall.
2. **Non-English SMB gaps — thin, but the channel shape is now known.** German accounting (lexoffice/sevDesk)
   returned **no forum threads at all**; every real signal came through **Shopify app reviews** and `omr.com`
   (a sevDesk reviewer wanting deeper payroll integration; sevDesk reportedly no longer allowing a German
   USt-IdNr. on invoices with a *Nachtext* workaround; a lexoffice B2B merchant wanting conditional English
   invoices). All single-merchant-specific. **For non-English, query app-store reviews, not forums. One more
   run at most.**

> **Important: ID 025 came from the OLD vein — `productideas.xero.com`, the project's best board. Do not read
> this week's success as vindication of the pivot.** The honest conclusion is the opposite of week 15's
> hypothesis: the vendor-board vein still had a row in it, and the new spaces had none.

### METHOD FINDINGS, in order of portability

1. **Hunt the competitor before scoring — 6-for-6**, and it now has a favourable case as well as five kills.
2. **Vote counts measure demand only, never whitespace** (the 304-vote kill above).
3. **Flippa MRR figures do not reconcile across views of the same listing.** A revived listing headlined
   *"previously $43k MRR… sitting at 10k MRR"* shows **AUD $36,245 MRR at 0.2x profit, asking USD $37,306**; a
   finance SaaS reads **~$14,000 MRR asking $350,000→$200,000** in one view and **$5,504 MRR at 1.7x revenue**
   in another. **Treat Flippa as asking-price anchors only, never as demand evidence.** Standing item, run 5.
4. **`capterra.com` confirmed a second time — product-name queries only, and it yields complaints, not prices.**
   Arborgold returned real review text (*"a very expensive software"*, *"Kind of expensive"*, *"things that
   should be part of the system are not getting updated"*, slow reports) but the listing price is *"Contact
   vendor"*. Week 15's "query products, not phrases" rule holds.
5. **Verify a hostname returns domain results before calling a channel dead** — week 15's rule, applied this
   week and it caught one: `communityhub.sage.com` *did* return real thread URLs, so it is live and my query
   shape was simply wrong.
6. **One `site:` per query** — week 13's rule, 5-for-5 runs.

### Channels

- **`productideas.xero.com` — still the best board in the project, and it produced the run's only new row.**
  Two queries returned a dense, dated, vote-counted cluster: cross-account bank search (**253 votes**, *"no
  plans… in the short term"*), batch-payment splitting (**347**, Jan 2026), Hubdoc PDF→CSV (**304**, Jun 2026),
  edit bank account on transactions (Mar 2026), fixed-asset depreciation in cash-basis reports (**167**),
  asset revaluation (**165**), custom payroll reports (Jan 2026), AU employee payroll details (**96**), AU
  leave provisions (**114**), attach files to leave requests (**100**), AU contact details (**65**), flexible
  pay periods (**43**), leave balances excluding next-year requests (**39**).
- **`communityhub.sage.com` — LIVE** (real thread URLs across gb/us/es locales). The *"not planned"* shape
  returned no status labels because **Sage routes requests to a separate Ideas board — find and test that
  board's hostname next.**
- **`capterra.com`** — second confirmation; product-name queries.
- **DEAD this week (zero from domain):** `community.smartsuite.com` (only `help.smartsuite.com` and the blog,
  which do confirm an Idea Exchange with Open/In Process/Complete statuses), `community.godaddy.com` (two
  phrasings).
- **`indiehackers.com`** — queried per week 15's guidance for build-in-public pricing data and returned mostly
  profile/history pages, not post bodies: a first paying user after 35 free signups (Jun 2026), first 8 users
  after a price drop (May 2026), one paid cold-email customer from 43 sends (Jul 2026). **Thin for pricing.
  Week 15 over-billed this channel; it is a competitor-discovery tool, nothing more.**
- **`practicalmachinist.com`** — one relevant thread, ~5,400 days old. Coverage is thinner than week 10 implied.
- **`accountingweb.co.uk`** — productive and worth keeping: supplied the second independent domain for the
  bank-transaction lead, with a bookkeeper quote. Its Xero threads skew 2–5 years old.

### Housekeeping

- **ID 018 RETIRED** (sub-$50 machine-shop quoting, composite 12, verdict NO) on week 15's standing nomination.
  QuoteBuddy sells the exact MVP at **$29/mo founding then $59/mo with a free tier**; flat do-not-build since
  2026-09-28 and six weeks moved nothing. Score frozen, moved to `## Retired Rows`.
  **Next retirement candidate: ID 010** (12, deep-dived, thesis gone to Sustalium).
- **ID 022 marked Stale** (11, first seen 2026-09-14, seven weeks, composite below 12 — the standing rule; it
  had been missed in prior sweeps). **ID 024 is NOT yet Stale** — first seen 2026-10-19, exactly two weeks old;
  it qualifies next run if nothing changes.
- **Active rows: 22** (+025, −018). **Ceiling: 14. Live rows at 13: one (ID 017).**
- **Report length: 1,422 words** against the ~1,400 target. Tables drafted first, prose to the remaining
  budget — the week-13 fix, now 4-for-4.

### Guidance for next week

1. **Git check first.** `git status -sb` must show a branch; confirm this week's commit is an ancestor of `main`.
2. **Hunt the competitor before scoring.** 6-for-6. Non-negotiable now.
3. **Re-validation priority order:** **ID 025** is the whole priority — it is the new ceiling and the most
   provisional row in the backlog. One question decides it: **does any Xero App Store app value a leave
   liability (not merely display balances)?** Specifically, has **LeaveCal added salary-data scope**, which
   would collapse Whitespace to 1 in a single stroke? Then **ID 017** only if a *new* angle on Ocean Pricing
   appears. **Do NOT re-check** ID 006 (closed), ID 001 (closed), ID 024 (re-scored), ID 018/021 (retired), or
   anything Stale.
4. **Two rows are now blocked on one unreachable host.** ID 017 and ID 025 both hinge on `apps.xero.com`. That
   makes it the highest-value single access request in the project — see escalation.
5. **Do not re-run the week-15 pivots blind.** Offline-first trades hit the same free-incumbent wall; non-English
   yields only app-store-review signal. **If non-English gets one more run, query app-store reviews, not forums.**
6. **Untested channel leads worth one query each:** **Sage's separate Ideas board** (hostname unknown — find it);
   `xero.uservoice.com/forums/250567-payroll-api` (surfaced incidentally this week — a **Payroll API** idea board
   distinct from the main product board, with Leave and completed categories; **never tried, and it is the board
   that would reveal API-level blockers before they cost a build**).
7. **Run the Flippa/Acquire anchors query** (standing item, 5-for-5 useful).
8. **The structural read, revised at sixteen runs.** Week 15 concluded the search space was exhausted and the
   method was fine. **This week is evidence the first half was wrong and the second half was right.** The
   vendor-board vein still had a composite-14 row in it; the two *new* spaces had none. The method's edge is
   that it kills fast and cheap — two candidates died in one query each. **Revised recommendation: stay in the
   vendor-board vein, but go one level deeper than the product board — to the API/developer idea boards**
   (item 6), which is where feasibility blockers live and where this project has repeatedly been surprised
   late (the week-15 BAS kill, ID 024's embed limit). **Do not spend another run opening new verticals.**
9. **Do not re-research** (additions this week): **bank-statement PDF→CSV for Xero/Hubdoc** (nine-plus priced
   rivals from $4.50, free tiers), **Xero wrong-bank-account transaction fixer** (free native find-and-recode,
   unreconcile restrictions, no recurring payment), **dumpster/roll-off and towing software** (free incumbents),
   **German lexoffice/sevDesk gaps** (single-merchant-specific), plus everything on the weeks 2–15 lists.
10. **Escalation, sixteenth run — and it is now a single, concrete, high-value ask.** Mode B again produced the
    week's findings, including a new ceiling row and two one-query kills, so the method is not access-starved
    for *discovery*. What it cannot do is **verify a negative**. **`apps.xero.com` is now the one host that
    would settle two rows at once** — ID 025's Whitespace (does any app value leave liability?) and ID 017's
    last open question. If one host can be allowed, that is the one. **`reddit.com`** and
    **`news.ycombinator.com`** remain wanted for buyer-voice complaints, which Indie Hackers demonstrably does
    not carry. Previously requested hosts remain on file.

---

## 2026-11-09 — Week 17

### STEP 0 — WebFetch UNAVAILABLE. **Mode B**, seventeenth consecutive run; failure mode unchanged from weeks 15–16.

Both probes failed instantly: `https://example.com` and `https://en.wikipedia.org/wiki/Main_Page` each returned
**`getaddrinfo ENOTFOUND`** — DNS non-resolution, identical to weeks 15–16. Per the brief I did not retry, did not
attempt curl, and switched entirely to Mode B.

**Infrastructure history: blocked in all 17 runs, by two mechanisms — 403 at the proxy (weeks 2–14), DNS
non-resolution (weeks 15–17).** The DNS form has now held three runs. Steady state, not a blip, not improving.

### Git check ran first per week 14's standing rule, and **it caught a real problem this time.**

`git status -sb` returned **`## HEAD (no branch)`** — a detached HEAD at `d1bb0e3` (week 16's commit), while local
`main` and `origin/main` both sat at `1a1083b` (week 15). The ancestor assertion **FAILED**. `git ls-remote origin`
then showed the remote's `main` already at `d1bb0e3`, so **nothing was lost — week 16 pushed fine and the local
clone's refs were simply stale.** Fixed with `git fetch origin main` + `git checkout -B main d1bb0e3`; the check
then passed clean. **New standing rule: if the ancestor check fails, run `git ls-remote origin` BEFORE concluding
anything is missing.** The container is cloned fresh weekly and can arrive on a detached HEAD with stale refs; that
is a checkout artefact, not data loss. Three weeks of this check paid for itself today.

### Honest read: **the ceiling moved back DOWN to 13 — week 16's upward move lasted exactly one week — and the
### week's genuine win is one clean new row that took the deep-dive slot by rule.**

**ID 025 re-scored 14 → 13** (Whitespace 3 → 2) on strong, specific evidence, while its *demand* strengthened.
**ID 026 (portable long service leave returns) is new at composite 12** and is the first deep-dive target in three
runs to be selected with no tie, no judgement call and no padding. **Two kills, one method unlock, one retirement.**

**Yield was BELOW the brief's 4–6 target: one new validated row, not four.** Stated plainly rather than padded —
three further candidates were worked and died (below), and two probed channels yielded grievance without a nameable
gap. One honest row plus one well-evidenced re-score is this run's true output.

### The competitor-hunt-before-scoring step fired for the SEVENTH time — and for the FIRST time it did not kill
### or move the target.

Weeks 12–16 ended five times with the competitor inside the complaint channel, and once favourably. On **ID 026**
the step ran first and came back genuinely clear: the only real incumbent feature (**Employment Hero's Portable LSL
Report**) is locked inside its own payroll platform at **A$10/employee/month, ~A$100 minimum monthly spend**, which
is a payroll *replacement*, not a cheap add-on; `paycat.com.au` is a **consultancy**, not a product; and the free
government portals are the lodgement **destination**, not a rival tool — both QLeave and the Victorian PLSA accept a
spreadsheet, so producing a validation-clean file from payroll data is exactly the unpaid work. **Cheap tier
unoccupied.** The step is now 7-for-7 as a *decision* step and stays mandatory pre-scoring.

### ID 025: the re-score is the run's most consequential finding, and the vendor did it.

Week 16 named one question as the whole priority: has LeaveCal added salary scope? **Answer: no — the favourable
week-16 finding HOLDS.** LeaveCal's AU listing still reads as leave visibility into calendar/email/Slack at **AUD
$18.00/mo for 6–20 employees** (a new band against week 16's AUD $15/10 members). But two *other* things moved:

1. **SCOPE COLLAPSE — Xero shipped two of the three regions.** NZ Payroll's Leave Balances Report now *"will also
   include the total leave liability as a dollar amount"*; UK is marked **accepted**, Xero having *"agreed a Leave
   Balances Report is a valuable addition and it's something we want to address."* **A row written AU/NZ/UK is now
   AU-only.** Only AU still carries *"Not in pipeline"* and *"not something we're planning to build in the
   immediate future."*
2. **A competitor plausibly ships the journal half.** A user on Xero's board was considering **Tanda** *because it
   automates leave accruals and creates the journals in Xero*; a third-party comparison claims Tanda values annual
   and LSL liabilities *"in the journal automatically, calculated against each employee's current hourly rate"* —
   **secondary and competitor-published; discounted, but no longer absent.** Tanda is sales-gated at **AUD
   $1.60–$9.60/user/module/mo**, bundle ~**AUD $10–16/user/mo**.

Also new: **Leave Balance** (`leavebalance.com`) at **$10/mo or $100/yr flat for unlimited employees** (its pages
also say AUD $29/mo and NZD $32/mo) — and **leave liability is absent from its pages too.** The wedge survives; the
market around it does not pay much. Monetization held at 4 on buyer difference, but that flat-unlimited anchor
should cut it to 3 if any priced liability-valuing rival appears.

> **RULE, new and important: "the vendor has no plans" is a PERISHABLE finding with a short half-life.** ID 025's
> whitespace rested on three regions of vendor inaction; two reversed within one quarter. **Score region-by-region,
> never as a bloc, and treat any single-report wedge sitting on a public vendor idea board as structurally fragile.**
> This is now ID 026's named biggest risk, evidenced rather than hypothesised.

### METHOD UNLOCK — **`reddit.com` and `news.ycombinator.com` ARE reachable under Mode B, via mirrors. A five-week
### escalation is partly withdrawn, and the diagnosis behind it is half-refuted.**

Weeks 12–16 escalated repeatedly that the missing ingredient was *buyer*-side complaint voice held by two
unreachable hosts. **Both were tested this run with WebSearch `site:` queries — which had apparently never been
done, the escalation having assumed WebFetch's block applied to search too. It does not.**

- **HN:** `site:news.ycombinator.com` returned real item URLs and verbatim comment text (*"I wish there was a better
  way to make spreadsheets use a database as a backend"*; *"I make a good living replacing Excel for small
  businesses"*). Two indexed **HN mirrors** are also queryable: **`hn.svelte.dev`**, **`brianlovin.com/hn`**.
- **Reddit:** `site:reddit.com` returned little from the canonical host but exposed a **dense indexed mirror
  ecosystem** — **`reddit.sentinel-team.org`** (dated snapshot pages, by far the most productive),
  `reddit.sudovanilla.org`, `libreddit.winscloud.net`, `reddit.fsky.io`, `pol1.lr.ggtyler.dev` — plus the
  aggregators `gummysearch.com` and `discury.io`, which carry quoted Reddit text. Real buyer quotes came back:
  *"Payroll alone has literally doubled in cost the last two years. I'm desperate for an alternative"*; a stack
  tallied at *"easily $400-500/month for tools that often don't integrate well with each other"*; *"spending 30+
  hours a month pulling data from accounting, CRM, and payroll tools."*

**MANDATORY CAVEAT: mirror text is SECONDHAND.** Label any such quote mirror-sourced; never cite it as a page read.
A `site:` on one mirror is not honoured reliably — one query aimed at two mirrors returned results from a third.

> **Honest read, against my own interest: the channel works for discovery, and its FIRST yield was generic.** Three
> queries produced no specific buildable gap — complaints were broad (manual admin, tool sprawl, price rises) and
> the one concrete thread was answered by named incumbents (**Fathom**, **LiveFlow**) inside the snippet. So
> weeks 12–16's diagnosis is **half-refuted twice over**: first by `indiehackers.com` in week 15, now by these.
> **The voice was not unreachable, and having it did not produce a row.** Use it to test a hypothesis already in
> hand, not to go prospecting. Three consecutive access escalations have now proved to be mis-diagnoses.

### Week 16's structural recommendation was run and **FAILED — stated plainly so it is not retried blind.**

Week 16 said: stay in the vendor-board vein but go one level deeper, to the **API/developer idea boards**. Done.
`xero.uservoice.com` is **live and deeply indexed** — both the Payroll API forum (250567) and the Accounting API
forum (5528) returned real request text, including one item at **1,217 votes** answered *"Currently, we've no plans
to work on this feature"* (near-neighbours at 1,226 and 1,243 votes/72 comments), plus missing-endpoint complaints
and *"when pulling the journals from Xero, we can not accurately recreate the balance sheet and P&L (as vital
journals are missing)."*

**But the recommendation was wrong for this project.** These are gaps that block *developers building
integrations* — plumbing, not a billable job a non-technical founder can sell to a business buyer. **Their real
value is feasibility intelligence:** the per-employee leave-balance rate-limit finding that set ID 026's
Feasibility score came from exactly this vein. **Query the API boards BEFORE a build decision, never as an idea
source.** That is the corrected rule.

### Kills and negative findings (cheap, and the vote-count rule fires again)

- **Consolidated / multi-org Xero group reporting — DEAD in one query. Seventh firing of the week-16 vote rule.**
  Board shows **264 votes** (multi-org combined reporting) and **216** (budgets on balance sheet), with consolidated
  reporting answered *"not currently planned."* **Joiin** occupies the exact slot, priced by company count at
  roughly **$23/mo for 1–2 companies**, $57 for 5–10, $139 for 20–50, $252 for 100+, **all features on every plan,
  unlimited users**; one reviewer runs it across *"over 40 Xero entities."* **264 votes with a $23 floor is not an
  opportunity.**
- **Reddit-research / pain-point-mining tooling — killed on arrival, and it is the project's own method as a
  market.** GummySearch is shutting down, vacating a known niche; one query returned `painonsocial.com`,
  `trend-seeker.app`, `bigideasdb.com`, `snoops.co`, `statichum.studio` and an Indie Hackers post titled *"we're
  building a GummySearch replacement and it does more"*, advertised at **$79–199/month**. A competitor concedes the
  real constraint is **Reddit's API access** — a moat a solo builder cannot cross. Whitespace 1.
- **Chrome-extension takeover (standing METHOD lead) — strengthened with hard dates, window already closed once.**
  Google removed **all remaining MV2 extensions from the Chrome Web Store on 31 August 2026** (confirmed 8 July
  2026); Chrome 138 stopped running MV2 in July 2025 and **Chrome 151 (28 July 2026)** removed the last MV2 code
  paths. Real dated cohort of extensions that died with users attached — failure mode is *"the developer never
  shipped a Manifest V3 rebuild."* **But headline categories are re-filled and the removal is ~10 weeks past.**
  Remaining value is narrow: niche MV2 listings with users and no MV3 successor. Sources conflict on 138 vs 139.

### Channels

- **`productideas.xero.com` — still the best board in the project, 17 runs running, and it produced the new row.**
  ID 026 came from *AU Payroll – Add portable long service leave report* ([47693666], **3+ pages**).
- **`xero.uservoice.com` — LIVE** (both forums, deeply indexed). Feasibility intelligence only; see above.
- **`community.reckon.com` — LIVE and valuable as a CROSS-PLATFORM CONFIRMER.** It carried the same portable-LSL gap
  on a different ledger, which is what lifted ID 026's demand beyond one vendor's backlog. Keep for triangulation.
- **Regulator sites are a first-class evidence channel and were under-used until now:** `qleave.qld.gov.au`,
  `plsa.vic.gov.au`, `leaveplus.com.au`, `actleave.act.gov.au` gave hard deadlines, penalty mechanics, file-format
  guides with *"Common Faults and Upload Codes"*, and a **dated forward obligation** (*"the expanded scheme will
  commence on 1 July 2026"*). They also publish **bookkeeper/accountant-facing pages**, which doubles as an
  acquisition channel. **Statute is checkable, dated and does not market at you — prefer it to vendor blogs.**
- **`apps.xero.com` — PARTIALLY REACHABLE, and week 16's single-host escalation is partly withdrawn.** `site:` on it
  returns zero; a **product-name** query returns its listing URLs with prices in the snippet. Same rule as Capterra:
  **query products, not phrases.**
- **Sage's separate Ideas boards — FOUND**, answering week 16's open item. Not on `communityhub.sage.com`: the
  hostnames are **`sagecity.com/.../i/...-ideas`** (per-product portals) and **Aha!-hosted** at
  **`sage200uki.ideas.aha.io`** and **`sageexperienceplatform.ideas.aha.io`**. Statuses exist and are mineable
  (*"Will not implement"*, *"Already exists"*, *"Planned"*, *"Shipped"*; Intacct uses *"Closed – Not Planned"*).
  **Untested for demand content — best channel lead for week 18.**
- **`community.airtable.com`** — live but yields grievance, not gaps (roadmap opacity, a petition relaying *"ZERO
  PLANS"*), mostly 2018–2019 and secondhand.
- **QuickBooks Online — UNMINEABLE, and this is why 17 runs keep landing on Xero.** Intuit staff answer with
  export-to-spreadsheet workarounds and refuse timelines (*"there's no specific time frame"*, *"there are no plans
  at the moment"*), and a user notes the dedicated feature-request page *"has been closed"*. **No public board with
  statuses or vote counts.** Do not re-probe for idea discovery.
- **Failed query shapes:** a generic `"is there a tool that" ... bookkeeper` exact-phrase query returned only
  affiliate listicles (one usable datum: **Booke AI at $129/business/month, no free trial**). A stray non-ASCII
  character in that query was **silently ignored rather than erroring** — check query strings before trusting a thin
  result.

### Housekeeping

- **ID 010 RETIRED** (Prop 65 audit/register, composite 12) on week 16's standing nomination. Score frozen, moved to
  `## Retired Rows`. **Next retirement candidate: ID 011** (12, deep-dived verdict NO, Whitespace 1, flat
  do-not-build with platform risk now that Shopify documents native purchase orders and supplier management).
- **ID 024 marked Stale**, exactly as week 16 predicted it would qualify (first seen 2026-10-19, three weeks,
  composite 10).
- **Active rows: 22** (+026, −010). **Ceiling: 13, back down from 14. Live rows at 13: two** (017, 025).
- **Flippa anchors run 6:** asking prices only, cuts dominate — AI-captioning SaaS **$175,000 → $110,000** (1.5×);
  B2C finance SaaS **$350,000 → $150,000** (−57%); e-commerce SaaS ~$1.3k MRR at **$9,500** (0.5×); the recurring
  WordPress↔CRM plugin at ~$3.2k MRR asking **$90,570** (**1.8×**, against week 15's 2.0× profit reading of the
  *same* listing — **cross-view inconsistency now confirmed across three runs**). An analysis of **651 listings**
  puts bootstrapped micro-SaaS at **~2.0× trailing revenue** and cautions these are asking prices, not closed deals.

### Guidance for next week

1. **Git check first** — and if the ancestor check fails, **run `git ls-remote origin` before concluding anything is
   missing.** Today that distinction was the difference between a false alarm and a real one.
2. **Hunt the competitor before scoring.** 7-for-7, now with one clean pass. Non-negotiable.
3. **Re-validation priority order: ID 026 first, and two specific questions decide it.** (a) Does **LeavePlus** — as
   distinct from PLSA, where it is confirmed — accept a **spreadsheet upload** at all? This run could not confirm
   it, and the MVP's whole shape depends on it. (b) Does any `apps.xero.com` app already ship a PLSL return?
   **Use a product-name query, not `site:`.** Then **ID 025**: watch for AU moving off *"Not in pipeline"*, and
   verify the **Tanda** journal claim against a non-competitor source. **Do NOT re-check** ID 017 unless a new
   Ocean Pricing angle appears, and do not re-check anything Stale or Retired.
4. **Score region-by-region, never as a bloc** (the new ID 025 rule). And treat *"the vendor has no plans"* as
   **perishable** — two of three regions reversed inside one quarter.
5. **Best channel lead: Sage's Ideas portals** (`sagecity.com/.../i/`, `sage200uki.ideas.aha.io`,
   `sageexperienceplatform.ideas.aha.io`). Statuses confirmed to exist; demand content untested. **One `site:` per
   query** (week 13's rule, 6-for-6).
6. **Regulator sites are now a named first-class channel.** Dated statutory obligations with penalties and published
   file formats are the most reliable demand evidence this project has found that is not a vendor board — and the
   regulators' bookkeeper-facing pages double as an acquisition channel. **Look for the next dated obligation wave.**
7. **Do NOT use the API/developer boards as an idea source** (week 16's recommendation, tested and failed). Use them
   as a **pre-build feasibility check**, which is where they are genuinely strong.
8. **Reddit/HN are available via mirrors — use them to TEST, not to prospect**, and always label quotes
   mirror-sourced. Three consecutive access escalations have now proved to be mis-diagnoses; **the next escalation
   must first prove the host is unreachable via WebSearch `site:`, not only via WebFetch.**
9. **Run the Flippa/Acquire anchors query** (standing item, 6-for-6 useful).
10. **The structural read at seventeen runs.** The vendor-board vein produced a clean composite-12 row and a clean
    deep-dive slot, so it is not dead — but **the ceiling has sat at 13–14 for sixteen consecutive runs and the
    binding constraint is no longer access.** It is that every gap big enough to pay for is either filled off-platform
    at $10–30/mo or shipped by the vendor within a quarter. **The one thing that demonstrably escapes that wall this
    run is statute**: a legal obligation with a deadline and a penalty cannot be undercut by a free tier, and the
    vendor has little incentive to build seven state-specific return formats. **Recommendation for week 18: hunt
    dated statutory obligations (new or expanding schemes with lodgement deadlines) in the same way this project has
    hunted vendor boards.** That is where ID 026 came from, and it is the first genuinely new vein in six runs.
11. **Do not re-research** (additions this week): **consolidated/multi-org Xero reporting** (Joiin from ~$23/mo),
    **Reddit-research tooling** (crowded, $79–199/mo, API moat), **QBO as a discovery channel** (no public board),
    **Airtable community for gaps** (grievance only), **Xero API/developer boards as an idea source** (plumbing, not
    jobs), plus everything on the weeks 2–16 lists.
12. **Escalation, seventeenth run — and it is now SMALLER than at any point in the project.** Mode B produced a new
    row, a well-evidenced re-score, two kills, a retirement and a method unlock. **Two previously escalated hosts
    (`reddit.com`, `news.ycombinator.com`) are now reachable via mirrors, and `apps.xero.com` is partly reachable by
    product-name query — so all three of last week's named asks are withdrawn or downgraded.** What remains genuinely
    valuable is **Mode A itself**, for one reason only: verifying a negative. Specifically, confirming no
    `apps.xero.com` app ships a PLSL return (ID 026's Whitespace 3) and reading LeavePlus's own employer pages for
    the file spec. **No single host would settle it this week** — the ask is the fetch capability, not an allowlist
    entry. Previously requested hosts remain on file.

### Report length note (housekeeping, week 17)

**1,510 words against the ~1,400 target — over, and deliberately so.** Tables were drafted first per week 13's fix
(5-for-5), but this run's two evidence cells carry an unusual number of direct quotes and cited prices, and four
trim passes could not reach 1,400 without deleting sourced evidence. **Evidence was kept and the overage recorded
rather than hidden.** Next run: cap each evidence cell at roughly three quotes and push the rest into the backlog
note, where there is no word budget.

---

## 2026-11-16 — Run 18

### Evidence mode: **B**. Step 0 ran first, before any research, and the block is UNCHANGED — but the failure signature has shifted and that matters.

`WebFetch` on **both** probe URLs failed with **`getaddrinfo ENOTFOUND`** — `example.com` and
`en.wikipedia.org`. **This is a DNS-resolution failure, not the 403 recorded in earlier weeks.** The
tool's own error text names the cause: a host *"fails to resolve like this when it is outside the
session's allowed network domains."* Per standing rule, **WebFetch was not retried for the rest of
the run and no curl/direct HTTP was attempted.** Mode B for the **18th consecutive run** — the
infrastructure block is **persistent, not intermittent**, across eighteen checks. Logging the
signature change because it slightly sharpens the diagnosis: an **egress allowlist at the DNS layer**,
not an HTTP-layer policy rejection.

### The run's most consequential finding is a CORRECTION TO MY OWN WEEK-17 CONCLUSION, and it should be read before anything else here.

Week 17 ran the competitor hunt on **ID 026** and reported, for the first time in seven firings, a
**clean pass** — recording `paycat.com.au` as *"a **consultancy**, not a product."* **That was wrong.**
Pay Cat ships **Pay Cat Toolbox** (one of nine named automations) whose portable-LSL report *"pulls
each worker's wages for the period straight from your Pay Cat Payroll file, applies the pay categories
that are reportable for your scheme, and fills in both the ordinary wages and annual rate of pay
columns for the QLeave spreadsheet import."* Its NSW and VIC guides price Toolbox at **$2 per active
employee per month** and state it **covers every state and territory scheme**. ID 026 re-scored
**12 → 11** (Whitespace 3 → 2; held off 1 only because Toolbox requires Pay Cat *Payroll*, a
replacement rather than a Xero add-on).

> **RULE, new: a "consultancy, not a product" verdict is NOT a competitor clearance.** It was reached
> last week from blog-shaped results on the vendor's domain. A single query this week — the vendor's
> **own product name** plus "pricing" — overturned it. **Before recording any cheap-tier pass, query
> the suspected incumbent's PRODUCT NAME and the word "pricing" explicitly.** Week 16's `apps.xero.com`
> lesson ("query products, not phrases") generalises to competitor clearance, and I failed to apply it.

So the competitor-hunt-before-scoring step is **8-for-8 as a decision step** — and its one apparent
exception has now been withdrawn. It killed three of this week's four candidates outright. **Keep it
mandatory pre-scoring; it is the highest-value step in this process by a wide margin.**

### Week 17's headline structural recommendation was RUN IN FULL and HALF-FAILED — and the failure mode is now specific enough to be actionable.

Week 17 recommended hunting **dated statutory obligations** the way this project has hunted vendor
boards, reasoning that *"a legal obligation with a deadline and a penalty cannot be undercut by a free
tier."* **Four probes ran. All four returned accurate, dated, penalty-bearing regulatory facts and
ZERO buyer complaint voice.**

- **UK packaging EPR** — small producers report full-year 2026 data by **1 April 2027**; but small
  producers *"will not be obligated to pay a Local Authority Waste Management fee, purchase PRNs or
  perform recyclability assessments"* — **the cheap segment has almost no obligation to tool for.**
- **US pay transparency** — a real dated wave (**Delaware 26 Sep 2027** >25 employees, **Illinois
  1 Jan 2027** 15+, **Columbus OH 1 Jan 2027** 15+, NY enforcement 2027), but mid-market HR buyers
  and Rippling-class incumbents, and **no complaint voice**.
- **US state paid leave** — the best mechanics of the four (Minnesota's **second** wage-detail
  submission for Paid-Leave-only employees; *"don't assume it also files Paid Leave"*; OnPay *"is
  unable to submit quarterly wage reports on your behalf"* without the Paid-Leave-only account number;
  **small-employer status at 0.66% vs 0.88% forfeited** if an employer *"has failed to report wages in
  one or more quarter"*) — but payroll providers do the filing, leaving only a thin checker.
- **MTD ITSA joint ownership** — **premise refuted outright** (below).

> **CORRECTED RULE, and this is the main structural output of run 18: statute alone yields CALENDARS,
> not DEMAND. Statute produced a row ONLY where it INTERSECTED A DOCUMENTED VENDOR DEFECT.** ID 027
> exists because CIS300 has a monthly deadline and a day-one penalty **and** Xero demonstrably
> under-reports it. **Week 19 should hunt that intersection — a statutory filing whose numbers come out
> of a ledger that gets them wrong — not statutory calendars.** Half of week 17's recommendation
> survives; the half that says "hunt statute" on its own does not.

### ID 027 — the new row, and the first time the ceiling has moved off 13 in seventeen runs.

**CIS300 pre-filing checker + nil-return watchdog for UK construction contractors on Xero. Composite
14 — highest in the backlog.** Two independent domains, both with verbatim text in the snippet:

- **`accountingweb.co.uk`** (*XERO - CIS mthly returns fail on cis mats only*): the return *"does not
  pull though this invoice value onto the report"* for materials-only invoices, and the poster's fix is
  **two offsetting £1 and −£1 lines** on a CIS labour code. **A user-invented hack is the strongest
  single demand signal this project has found all year** — someone is paying in workarounds already.
- **`productideas.xero.com`** (*CIS Monthly Return - To include material only bills*, 49471805, 2025,
  still discussed **May 2026**): *"materials were not being reported via our submissions on Xero."*
  Sibling idea *CIS - Ability to add CIS Codes* (45000574) is **Not in pipeline** since Nov 2025 —
  *"only one labour and one materials code"*, forcing a firm to *"either operate the CIS function or
  analyse costs using account codes, but not both."*
- **Statutory half, independently sourced:** CIS300 due the **19th**; **£100 automatic from day one**,
  **£200** at two months, **£300 or 5%** at six and twelve. **From 6 April 2026 nil returns are
  compulsory again** — confirmed by **`cipp.org.uk`** (the payroll profession's institute, *not* a
  vendor) plus `bdo.co.uk` and several practices.
- **Competitor hunt PASSED** (only the second genuine pass ever): **Chalkstring** $49/user/mo
  (Capterra) or $200/mo (Software Advice); **Archdesk** £690/mo (Software Advice), $420/$800
  (SaaSWorthy). A targeted query for cheap Xero CIS add-ons returned **nothing** — logged as a
  **yellow flag**, not as good news.

**Named biggest risk, and it is worse than ID 026's:** the materials-only idea is **OPEN and actively
discussed, NOT "Not in pipeline"** — so this is **the most patchable wedge this project has ever
backed**, directly against ID 025's perishability rule. And **the sources conflict on whether
materials-only subcontractors belong on the return at all**: one AccountingWeb thread reports the CIS
helpline saying such a subcontractor *need not appear*, and Xero support reportedly told the first
poster HMRC doesn't want materials without CIS labour. **Verify HMRC's position before any code.**

### ID 025 — evidence upgraded, score held at 13, and the correction favours the row.

Week 17 discounted the Tanda journal claim as competitor-published. **It is now confirmed from Tanda's
own documentation** (`help.tanda.co`): liability is *"worked out by multiplying accrued hours by the
employee's hourly rate and the leave loading"*, and **leave liability accounts are included in the
payroll journal after the next pay run is posted**. So the **annual-leave half is genuinely taken.**
**But the decisive nuance cuts the other way: Tanda's long service leave (calculated) type does NOT
post like regular leave — its liability sits in a separate LSL Liability Report.** **The LSL half of
the wedge survives.** Whitespace stays 2, composite stays **13**. The deciding question (has Xero AU
moved off *"Not in pipeline"*?) was **not re-probed** — budget went to ID 026's two named questions and
the new row. Still **AU-only**; keep scoring region-by-region.

### ID 026's two named questions from week 17 — both answered, one negative.

- **(a) Does LeavePlus accept a spreadsheet upload? NO.** A Xero community comment: LeavePlus
  *"doesn't allow file upload, can only enter data manually"*; its own quarterly-returns page describes
  completing the return online, and its portal's *"securely upload and download documents"* refers to
  documents, not returns. **VIC construction is out of MVP scope.** What survives: **PLSA takes a
  spreadsheet** (*"enter data directly or upload a spreadsheet"*, upload *"may be easier for employers
  with more than 30 workers"*, a *"new workers"* tab on first return, states in capitals), and
  **QLeave takes a spreadsheet import** — confirmed indirectly but clearly by Pay Cat's own report
  targeting *"the QLeave spreadsheet import."*
- **(b) Does any `apps.xero.com` app ship a PLSL return?** Product-name query found none. **Negative
  not fully verifiable under Mode B** — this remains the one thing Mode A would settle.

### Channels

- **`productideas.xero.com` — still the best board in the project, 18 runs running, and it produced the
  new row again.** **The high-value discovery this run is a STATUS INDEX PAGE:
  `/forums/967133-reports-tax/status/5361156` = "Reports & tax: Not in pipeline (50 ideas)."** It
  yielded four candidates in one query (CIS codes, fixed assets, multi-country VAT/OSS, detailed
  transaction-level P&L, custom payroll reports). **Mine the status-index pages per forum, not
  individual ideas — this is the single best query shape found since week 13.** Note the forum itself
  shows **913 ideas "Hot"** in Reports & tax.
- **Sage Ideas portals — week 17's "best channel lead" is TESTED and SPENT.** `sage200uki.ideas.aha.io`
  is **live and genuinely mineable** (real statuses and votes: *Drill Down Reports* **115 votes**,
  *"Idea Accepted - Gauging Support"*, 17 Nov 2023; stock-transaction revamp **46 votes**; a Delivered
  2018 item) — **but a 115-vote ceiling fails this project's own vote-count rule, and Sage 200 is
  mid-market sold through resellers: the wrong buyer.** `sageexperienceplatform.ideas.aha.io` is
  reachable but **thin** (status filters all showing **count 0**). **`sagecity.com` — `site:` DOES NOT
  RESTRICT** (leaked Wikipedia and Microsoft Learn), and yields grievance not gaps. **Deprioritize all
  three.**
- **`accountingweb.co.uk` — NEW, LIVE, and the best new channel since `community.hubspot.com`.** It
  supplied half of ID 027's evidence, including the £1/−£1 hack. **It is practitioner voice (accountants
  and bookkeepers describing client problems), which is exactly the buyer-side voice weeks 12–16 kept
  escalating about.** Its *Any Answers* threads are indexed and quote well. **Top channel priority for
  week 19.**
- **`cipp.org.uk` — NEW and authoritative.** A professional institute, not a vendor or a law firm; it
  confirmed the April 2026 CIS nil-return change. **Professional institutes (CIPP, AAT, ICB, ICAEW) are
  a better class of source than vendor blogs for dated obligations — add them to the regulator tier.**
- **`help.tanda.co` — vendor help-docs as a COMPETITOR-VERIFICATION channel.** It settled the Tanda
  question that week 17 could only source from a competitor comparison. **Generalise: to verify whether
  a rival really ships a feature, query ITS OWN HELP DOCS, not comparison pages.**
- **`site:reddit.com` on the canonical host — ZERO Reddit results again**, consistent with week 17.
- **MY OWN QUERY ERROR, recorded so it is not mistaken for a channel death:** I queried
  `reddit.sentinel-team.org` as **bare text, not as `site:`**, and got Gumroad template sellers. **The
  mirror channel is NOT disconfirmed — the query shape was invalid. Always `site:<mirror>`, one `site:`
  per query** (week 13's rule, now 7-for-7).
- **`site:news.ycombinator.com` + "I wish there was" — CONFIRMS week 17's warning: it prospects badly.**
  Real verbatim wishes came back, all generic or non-buyer (a *"document vault"* for vendor contracts,
  a fees-owed service, someone who *"would pay for"* a hierarchical undo view in Zed, a wish for a
  business *"just fixing most annoying bugs"* answered by *small bounties rarely cover the cost*).
  Threads up to ~10 years old. **Also: the engine does not filter by date — adding a year to a query
  does NOT narrow it.** Use mirrors/HN to TEST only.
- **Chrome MV2 takeover method — THIRD failed conversion; retire it as a search target.** An exact-phrase
  1-star-review query returned almost entirely `superchargebrowser.com` listicles (one vendor with a
  commercial interest in recommending replacements). Dates still conflict across sources. One genuinely
  new datum, as a **warning**: **QuickLens** was listed for sale in late 2025, **changed owner Feb 2026,
  and a malicious update landed within days.** Buying an abandoned extension carries a security tail.

### Kills (all cheap, all from the Xero "Not in pipeline" index)

- **Xero fixed assets / depreciation — KILLED, incumbent occupies BOTH halves.** Strong voice existed
  (*"couldn't believe the depreciation schedule had no way to account for private use"*; Xero's own
  *"creating manual journals is the only available option"*; a two-journal workaround; *"other
  fundamentally broken things are labelled as 'not in pipeline'"*; tax books only for **AU/NZ**, with
  **UK/US/ZA accounting depreciation only**). But **AssetAccountant** on the Xero App Store already does
  *"tax depreciation rules for several countries"* **and one-click journal posting**, at **$6–$12 per 100
  assets + $4/loan**, with third-party listings at **$1 per client register**. Whitespace 1.
- **EU multi-country VAT / OSS — KILLED.** **hellotax** OSS Reports **from €41/mo**, filings **from
  €75/mo**; Taxually quote-gated at an estimated €49–99/mo. Also squarely in the *heavy data-compliance*
  category the brief says to avoid.
- **HubSpot report→Sheets / ACV-per-month — KILLED.** Real voice (*"API doesn't export reports as they
  are"*, *"can't calculate annual contract value divided by 12"*), but **Coefficient** at **$49/mo with
  a free tier** and Skyvia are named **inside the complaint threads themselves**. Threads **400–3,400
  days old**.
- **MTD ITSA joint ownership — PREMISE REFUTED.** **Hammock** already ships per-owner quarterly
  submissions; the rules have **no joint filing** by design; and bridging software **VitalTax at ~£30 +
  VAT per YEAR** sets a price floor no solo entrant can live under.

### Parked (not scored, deliberately)

**UK guaranteed-hours duty for zero/low-hours workers (Employment Rights Act 2025, 2027).** The closest
shape to another ID 026 found all run — a new statutory duty **calculated from rota/timesheet data**,
with law firms confirming the burden (*"rolling 12-week subsequent reference periods could increase the
administrative burden"*; *"with workers potentially having different reference periods this could be
administratively difficult"*). **Parked because the rules are not fixed:** reference-period length
(12 weeks preferred, alternatives consulted on, subsequent period *"does not have to be the same"*),
**mean vs median** still open, and the low-hours threshold proposed *"within the range of eight to 20
hours per week."* Consultation closed **25 Aug 2026**; commencement 2027, dates depend on regulations.
**And zero buyer voice — every source is a law firm or HR vendor.** Earns a row only when the regulations
fix the method AND real employer complaint voice appears.

### Housekeeping

- **ID 011 RETIRED** (supplier PO chasing, composite 12) on week 17's standing nomination. Score frozen,
  moved to `## Retired Rows`. **Next retirement candidate: ID 001** (accessibility scan, composite 12,
  Whitespace 1, re-scored down twice, deep-dived back in week 2 — the oldest row still active).
- **Active rows: 22** (+027, −011). **Ceiling: 14 — the first move off 13 in seventeen runs.** Live rows
  at 13+: three (027, 025, 017).
- **No new Stale marks.** Every row below composite 12 is already Stale; ID 026 fell to 11 but is one
  week old. Rows at exactly 12 (006, 001, 012, 003) are not below the threshold.
- **Flippa/Acquire anchors, run 7 — and the cross-view inconsistency is now 4-for-4.** No
  listing-level November data surfaced. **Flippa's own figures are profit-based** (*"2.5× to 4.5× profit
  (SDE)"*; **H1 2026 average 2.47×, top quartile 4.06×**) while **third-party guides are MRR-based and
  far higher** (*"25–45× MRR"*, *"25-30x MRR"*). One source states the reconciliation rule explicitly:
  *"Flippa listings usually quote profit multiples, not MRR multiples."* Live anchors: ~**€1,336 MRR**
  asking ~**€8,500** at **0.6×**; another at **4.6×** reduced; `spyderads.app` at ~**$3k MRR**. Churn
  benchmark: under 5%/mo healthy, under 3% premium. **All asking prices, not closed deals.**

### Guidance for next week (run 19)

1. **Git check first**, and `git ls-remote origin` before concluding anything is missing. Clean this run.
2. **Hunt the competitor before scoring — 8-for-8, and query the incumbent's PRODUCT NAME + "pricing".**
   Non-negotiable. The ID 026 correction happened because last week's pass skipped that exact step.
3. **Mine Xero's STATUS-INDEX pages, forum by forum.** The *"Not in pipeline"* index for Reports & tax
   gave four candidates in one query. Do the same for Payroll, Invoices & quotes, Banking, Practice tools.
   **This is the best new query shape since week 13.**
4. **`accountingweb.co.uk` is the top channel priority** — practitioner voice, indexed *Any Answers*
   threads, and it supplied the best demand signal of the year (the £1/−£1 hack). **Query it for
   "doesn't pull through", "workaround", "fails" + a named platform.**
5. **Hunt the INTERSECTION, not statute alone:** a statutory filing with a deadline and a penalty whose
   numbers come out of a ledger that gets them wrong. That is the corrected week-17 recommendation and
   it is the only thing that has lifted the ceiling.
6. **Re-validation priority for ID 027, and one question decides it: what is HMRC's actual position on
   materials-only subcontractors on the CIS300?** Sources conflict and the whole wedge rests on it. Try
   `gov.uk` CIS340 guidance and `cipp.org.uk`. Second: has Xero shipped the materials-only fix? Then
   **ID 025**: has Xero AU moved off *"Not in pipeline"*? **Do NOT re-check** ID 017, ID 026 (just
   re-scored), or anything Stale or Retired.
7. **Verify a rival's feature from ITS OWN HELP DOCS**, never from comparison pages. That settled Tanda.
8. **Professional institutes (CIPP, AAT, ICB, ICAEW) join the regulator tier** as dated-obligation
   sources — better than vendor blogs, and they publish practitioner-facing pages that double as an
   acquisition channel.
9. **Mirrors with `site:`, one `site:` per query, to TEST not prospect.** My bare-text mirror query
   failed this run; that is a query error, not a channel death.
10. **Do not re-research** (additions this run): **Xero fixed assets/depreciation** (AssetAccountant
    $6–12/100 assets), **EU multi-country VAT/OSS** (hellotax from €41/mo), **HubSpot report→Sheets**
    (Coefficient $49/mo + free tier), **MTD joint ownership** (Hammock ships it; £30/yr floor),
    **Sage Ideas portals** (live, 115-vote ceiling, wrong buyer), **Chrome MV2 takeover as a search
    target** (3 failed conversions), **statute-only calendars** (EPR, pay transparency, paid-leave) —
    plus everything on the weeks 2–17 lists.
11. **Escalation, eighteenth run — unchanged in substance and still small.** Mode B produced the
    highest-composite row in the project's history, a self-correction, four kills, a retirement and two
    new channels. **The one genuine Mode A need is verifying a NEGATIVE** — specifically that no
    `apps.xero.com` app ships a PLSL return (ID 026) — and now a second: reading HMRC's CIS340 guidance
    directly rather than through practice blogs that conflict. **No single host would settle it; the ask
    is the fetch capability.** Previously requested hosts remain on file.
12. **The structural read at eighteen runs.** The ceiling moved — 13 → 14 — for the first time in
    seventeen runs, and it moved for a specific, repeatable reason: **ID 027 is the first row where a
    dated statutory penalty and a documented vendor defect point at the same number.** Statute alone
    gave calendars; vendor boards alone gave gaps that are filled at $10–30/mo or shipped within a
    quarter. **The intersection is the vein, and run 19 should work it deliberately rather than by
    accident.** The honest caveat, stated against my own result: ID 027's wedge is an **open** defect,
    which makes it the most patchable thing this project has backed — the ceiling may well come back
    down next quarter.

### Report length note (housekeeping, run 18)

**1,507 words against the ~1,400 target — over by ~7%, and recorded rather than hidden** (week 17 was
1,510, so this is flat, not worse). Week 17's fix was applied: tables drafted first, and evidence cells
capped at roughly three quotes with the remainder pushed into the backlog notes where there is no word
budget. **Three further trim passes could not reach 1,400 without deleting sourced evidence**, and note
that `wc -w` counts markdown table pipes and bold markers as words, so prose is nearer the target than
the figure suggests. **Evidence was kept.** Next run: consider moving the "killed this week" bullets
entirely into the backlog and leaving a one-line pointer in the report.

---

## 2026-11-23 (run 19) — Mode B. The ceiling reversed, and it reversed on the exact risk week 18 named against its own result.

**STEP 0 — WebFetch re-checked first, before any research. BLOCKED.** `example.com` and
`en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND` — DNS-level refusal, i.e. the egress
allowlist, not a 403 this time. No retries, no curl, no direct HTTP. **Mode B, run 19 of 19. The
infrastructure block is PERSISTENT, not intermittent, and the failure mode has changed from 403 to
ENOTFOUND, which is worth recording: the proxy is now refusing resolution rather than the request.**

### The headline: ID 027 fell 14 → 12 in one week, on the one question week 18 named as decisive.

Week 18 set the question itself: *what is HMRC's actual position on materials-only subcontractors on
the CIS300?* **Answered, and it answers against the row.**

- **Two independent posters on the same `accountingweb.co.uk` thread** (*Does a payment for materials
  only have to be reported in the monthly CIS return?*) report the **HMRC helpline** telling them no
  entry is needed: *"Like annec55 I was told by HMRC that if a payment to a sub-contractor is materials
  only, no entry is required on a CIS return."*
- **`ltaccounting.uk`** states it flatly: *"if a subcontractor issues an invoice for materials alone—with
  no associated labour or construction services—CIS does not apply."*
- **HMRC's own CIS300 notes** say boxes 4.5/4.6 are completed *only where you have made a deduction* —
  and there is no deduction on materials.
- The other side does exist — an **AAT forum** answer recommends listing materials at nil deduction,
  *"It is down to the contractor to make sure this is right as if not it will be them who are liable to
  pay the tax"* — **but a checker cannot be sold on a rule its own sources dispute.** Hence **Demand
  4 → 3 AND Monetization 4 → 3**, composite **14 → 12**.
- **Second blow, and it is the one week 18 predicted:** the Xero idea (49471805) is **still open**, with
  comments into **May 2026** (*Lawrence Rossi commented · May 21, 2026*). Xero's shipped CIS work went
  elsewhere entirely — a **CIS audit report**, in-Xero subcontractor verification, automatic deduction
  calculation — none of it touching materials-only bills.
- **Third: the founding evidence is ~1,400 days old**, and Xero support's reported line (*HMRC doesn't
  want materials on the return without CIS labour*) now reads less like a bug than like Xero implementing
  the majority view.

**The structural lesson, stated plainly because week 18 stated it first against itself:** week 18 wrote
that ID 027 was *"the most patchable thing this project has ever backed"* and that *"the ceiling may well
come back down next quarter."* **It came back down in seven days.** The caveat was right and the score
was too generous. **Rule hardened: an OPEN vendor idea cannot carry Demand 4. Status durability is part
of demand, not a separate note.**

### ID 025 — week 18's open question answered in the row's favour. Held at 13, now joint ceiling.

*Has Xero AU moved off "Not in pipeline"?* **No.** Idea 45750322 carries a dated admin response —
**Not in pipeline, Admin David Reynolds (Admin, Xero) responded · Nov 27, 2025** — confirming automatic
leave liabilities are not on the roadmap. **Xero publishes what the status means** (considered, *"isn't
on the foreseeable roadmap"*, stays open for votes), which makes it a durability signal rather than a
guess. Two siblings sharpen it: *Calculate future leave balances* declined **Aug 2025**, *Custom payroll
reports* answered **Jan 2026** (*"not in our current pipeline"*). **No score change — the binding
constraint was always Whitespace 2, not patchability.** The ID 025 / ID 027 contrast is the run's most
transferable finding: **twelve months of "Not in pipeline" versus an open idea that sank in a week.**

### Two new rows, both 12. Reported short on purpose.

- **ID 029 — correct-PAPDIS pension file builder. Took the deep-dive slot. Best-shaped wedge in several
  runs.** The defect is an **export** defect: Xero folds salary-sacrificed amounts into the employer
  contribution field and omits any scheme beyond the main one. **Three independent domains**, and the
  decisive quote is **Xero's own admin, Feb 2026, on a Not-in-pipeline idea**: *"only the workplace
  pension scheme will populate the report… additional pension pay items, which require manual adjustments
  with your provider."* Plus a user: *"XERO is unable to do this and requires manual intervention in XERO
  and at NEST."* Plus `accountingweb.co.uk`: NEST rejections and *"ended up keying the figures in
  manually."* **The competitor finding is the nuance that makes it: PensionSync (from £5+VAT/mo) has NO
  live Xero API connection — it ingests the same broken PAPDIS export via "Flexible File Upload." The
  incumbent forwards the defect rather than fixing it.** And **PAPDIS is an open published standard**
  (papdis.org 1.0/1.1; Smart Pension and Intuit field specs public; Jarvis publishes upload file rules) —
  the most build-friendly spec situation this project has found.
- **ID 028 — AE re-declaration-of-compliance watchdog. Scored 12, lost the tie-break.** Clean intersection:
  a **£400 fixed penalty** (then **daily £50–£10,000**) on a filing due **5 months after the 3rd
  anniversary of staging**, required **even with no staff to re-enrol** — a nil-return trap. Real priced
  voice on `accountingweb.co.uk`: *"a penalty from the Pension Regulators of £400 for not re-declaring in
  time"*, *"We missed the appeal window, as we were not aware in time."* **The mechanism is documented by
  the incumbent itself:** BrightPay — the deadline *"does not change according to the re-enrolment date
  you have chosen"* — while **Xero prompts on the chosen re-enrolment date**, i.e. the software tracks a
  different date from the one the penalty attaches to. **Demand held at 3 because the voice is years old**,
  and one quote cuts against the buyer: the prior accountant *"saw it as beyond scope of their engagement"*
  — practices may decline to own the deadline precisely because owning it creates the exposure.

**Only two new rows against a 4–6 target. Deliberate.** Two further leads were taken to a verdict and
**parked unscored** rather than written up as ideas (escheatment; ECCTA). Padding was available.

### NEW TIE-BREAK RULE (week 8's rule was insufficient this run)

ID 029 and ID 028 tied at **12** with **Whitespace 2 each**, so week 8's whitespace tie-break could not
separate them, and every row at 13+ was already dived while every other never-dived row sat at 11 and
Stale. **Secondary tie-break, now recorded in the backlog: demand-evidence strength, then evidence
recency.** ID 029 won on both (4 vs 3; three domains vs two; Feb 2026 admin quote vs a years-old thread).

### Channels and methods

- **The Xero status-index method from week 18 WORKS BUT NEEDED A FILTER, and the filter is what produced
  ID 029.** Mined per forum as instructed: **Invoices & quotes: Not in pipeline (58)**, **Banking & chart
  of accounts (16)**, **Users & setup (12–16)**. **The harvest was almost entirely unusable, and the
  reason is structural: most Not-in-pipeline items are UI changes only Xero itself can make** — a
  Description column on the invoice list, recalling a sent invoice, tabbing between payment accounts,
  cross-account search, an unpaid-invoices homepage summary, a CoA export with prior-year balances.
  **None can be sold as an external app.** **The addressable subset is DATA, REPORT and FILING gaps** —
  what an outside app can recompute from the API and hand back. That is ID 025, ID 026 and ID 029 exactly.
  **Rule: read the index, discard every UI/interaction item on sight, keep only data/report/filing items.**
- **NEW FORUM, and it is buyer-side by construction:**
  `productideas.xero.com/forums/**940636-for-accountants-bookkeepers**` is a distinct board from the
  product forums and supplied ID 029's first quote. **Rank it above the general forums** — it is the
  practitioner-voice board weeks 12–16 kept asking for, inside the channel that already works best.
- **`accountingweb.co.uk` delivered again, on all three jobs this run** — it supplied ID 029's third
  domain, ID 028's priced penalty voice, AND the evidence that demolished ID 027. **Confirmed as the
  project's best channel alongside `productideas.xero.com`. Keep it top priority.**
- **Verify a rival from its own docs — 2-for-2.** BrightPay's own documentation gave ID 028 its mechanism;
  **PensionSync's own quick-start guide** gave the decisive admission that it has no live Xero API
  connection. **This is now the single highest-yield competitor technique in the project.**
- **Statute-first queries failed twice, and the failure is informative.** **Payday super (AU, 1 Jul 2026)**:
  rules confirmed (contributions received by the fund within **7 business days** of payday; ATO clearing
  house closed) but **every source is vendor marketing**, Xero asserts it is handled, and **no penalty
  detail and no complaint voice surfaced** — dead as an idea. **ECCTA**: strong mechanism, no voice, and
  the **18 Nov 2026 backstop passed five days before this run**. **Confirms week 18: statute alone gives
  calendars. Lead with the DEFECT and find the statute second, not the reverse.**
- **The engine ignores `OR` and quoted operators** — compound queries silently broaden (it said so
  explicitly this run). Week 13's one-`site:`-per-query rule generalises: **one concept per query.**
- **Flippa/Acquire anchors, run 8 — and a FOUR-WEEK CLAIM OF MINE IS WRONG.** Weeks 15–18 logged a
  "cross-view inconsistency" between Flippa's multiples and third-party MRR multiples. **Convert the
  units and most of it dissolves: 25–45× MRR = 2.1×–3.75× ARR, overlapping Flippa's stated 2.0×–3.5× ARR
  almost exactly.** The only real gap is **basis — revenue vs profit** (vs **2.47× profit**, H1 2026
  average; top quartile **~4.06×**), which is two denominators, not a disagreement. **New datum:
  Acquire.com median 3.9× in both 2024 and 2025.** Deal-size pattern (cited to Flippa, unverified):
  **1.68× profit for $0–$100K, 2.85× for $100K–$500K**. **Rule: convert to a common denominator before
  calling two sources inconsistent.** Caveat unchanged: **no listing-level November data in eight runs**;
  all figures are asking prices or guide ranges.

### Housekeeping

- **ID 001 RETIRED** (accessibility scan, composite 12) on week 18's standing nomination — oldest active
  row, two downward re-scores, category went free. Score frozen, moved to `## Retired Rows`.
  **Next retirement candidate: ID 003** (maker COGS, composite 12, Whitespace 1, flat do-not-build since
  2026-09-21) — or **ID 012** if the Google API blocker is still judged near-fatal.
- **Active rows: 23** (+028, +029, −001). **Ceiling: 13** (025, 017) — **down from 14.** First ceiling
  reversal in the project's history.
- **No new Stale marks.** ID 026 (11) turns three weeks old next run and becomes the first candidate.
  Rows at exactly 12 are not below the threshold.
- **Report length: 1,507 words** against the ~1,400 target, **flat against weeks 17 and 18 (1,507 / 1,510)**
  after **four** trim passes. **One genuinely new lever found: converting the top-10 snapshot from a
  markdown table to a numbered list saved ~90 words**, because `wc -w` counts every pipe as a word.
  **Next run: draft the this-week ideas section as a list too, and keep tables only where columns carry
  real comparative weight.** Evidence was not deleted to hit the number.

### Guidance for next week (run 20)

1. **STEP 0 first, always.** Note the failure mode has changed to **ENOTFOUND** — record which it is.
2. **Lead with the DEFECT, find the statute second.** Statute-first produced two dead ends this run
   (payday super, ECCTA) and has never produced a live row. Defect-first produced ID 029.
3. **Mine the Xero status indexes with the UI/DATA filter**, and start with the **new
   `940636-for-accountants-bookkeepers` forum**. Forums not yet indexed: Practice tools, Projects &
   tracking (7 ideas), Contacts, Files.
4. **ID 029 is the re-validation priority, and ONE question decides it: does Xero's payroll API expose
   per-pay-item pension detail (salary-sacrifice legs, additional pension pay items) at the granularity
   a corrected PAPDIS file needs?** If the API flattens what the UI report flattens, the row dies.
   Try `developer.xero.com` payroll UK endpoints. **Second**: is PensionSync's "from £5+VAT/mo" current?
5. **Do NOT re-check** ID 027 (just re-scored), ID 025 (just re-validated), ID 026, or anything Stale or
   Retired. **ID 027's remaining open question, if ever cheap:** did Xero ship the materials fix? Low value.
6. **Competitor hunt before scoring — 10-for-10.** And **verify from the rival's own docs** (2-for-2 this
   run, and it decided ID 029's whitespace).
7. **Score status durability INTO demand.** An open vendor idea caps demand at 3. *Not in pipeline* with a
   dated admin response is the only durability evidence this project has ever found that held up.
8. **Address the concentration risk explicitly.** Every row at 12+ is now a UK/AU accounting-platform
   add-on. That is a property of the method, not of the market. **Spend at least two queries in a
   non-accounting category the brief prefers** (browser extensions, Notion/Airtable templates, niche
   directories) using the defect-first shape, and record the result either way.
9. **Do not re-research** (additions this run): **payday super AU** (vendor-only sources, Xero asserts
   coverage), **ECCTA / Companies House ID verification** (deadline passed, no voice), **US escheatment**
   (vendor-only voice, rules already free at EscheatRules.com), **pension re-declaration as a standalone
   calendar** (it is ID 028 now; do not re-open as a new idea), **Xero UI-only Not-in-pipeline items**
   (structurally unaddressable) — plus everything on the weeks 2–18 lists.
10. **Escalation, nineteenth run — narrowed to ONE concrete question.** Mode B again produced two new rows,
    a ceiling reversal, a new forum, a hardened scoring rule and a self-correction. **The single Mode A
    need is now ID 029's API-granularity question**, which is a documentation read on `developer.xero.com`
    and nothing more. The older negative-verification needs (no `apps.xero.com` app ships a PLSL return;
    HMRC's CIS340 text directly) remain on file but are lower value. **The ask remains the fetch
    capability, not any single host.**
11. **The structural read at nineteen runs.** Week 18 called the intersection of statute and vendor defect
    "the vein." **Run 19 refines that: the vein is a vendor DEFECT in a DATA EXPORT, with the statute as
    the reason anyone cares.** ID 029 is the cleanest instance yet — the data exists, the standard is
    public, the incumbent forwards the bug, and the vendor has said in writing it will not fix it. **And
    the honest counterweight, stated against my own best row: a £5/month incumbent sets the price, so the
    risk has moved from "will it get patched" to "can it be charged for."** That is a better problem than
    the project had last week, but it is not a smaller one.

---

## 2026-11-30 (run 20) — Mode B. A new primary-source channel opened, and it re-scored a row inside the hour.

**STEP 0 — WebFetch re-checked first, before any research. BLOCKED.** `example.com` and
`en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND` — identical to run 19, i.e. DNS-level
refusal by the egress allowlist. No retries, no curl, no direct HTTP. **Mode B, run 20 of 20. The
block is PERSISTENT and the failure mode has now been ENOTFOUND (not 403) for two consecutive runs.**

### The headline: `caselaw.nationalarchives.gov.uk` works, and it is the best new demand channel since AccountingWEB.

Found by accident inside ID 028's mandatory pre-dive competitor check, and it immediately moved a
score. First-tier Tribunal penalty appeals give what neither vendor marketing nor a five-year-old
forum thread can: **a named party, a dated penalty notice, a quantified amount, and the taxpayer's
own failed excuse.** It supplied, in two queries:

- **Mill Hill Motors Ltd v The Pensions Regulator [2024] UKFTT 408 (GRC)** — fixed penalty notice
  **24 Oct 2023** for failing to re-declare by the Compliance Notice deadline (early Aug 2023);
  re-declaration not completed until **6 Dec 2023**.
- **Summerhouse Solutions Limited v TPR [2026] UKFTT 10 (GRC)** — a **£400** appeal lost on
  jurisdiction because the review request fell outside the statutory **28 days**: *"the tribunal
  cannot reach the merits because jurisdiction is absent."* **A 2026 judgment — the most recent hard
  evidence this project has ever cited.**
- **Practical Law** (`uk.practicallaw.thomsonreuters.com/w-041-8827`) — a further £400 re-declaration
  appeal dismissed for **no reasonable excuse**.
- *Talkative Ltd* (TC07172), which carried ID 030.

**Sibling routes that also returned real text:** `iclr.co.uk`, `uk.practicallaw.thomsonreuters.com`,
`assets.publishing.service.gov.uk` (Upper Tribunal PDFs). **Rank the class immediately below
`accountingweb.co.uk` and `productideas.xero.com`.**

**Query shape that worked:** *party name + regulator + penalty amount + "tribunal"*, or the exact
statutory duty name + "penalty appeal". **The shape that FAILED:
`site:caselaw.nationalarchives.gov.uk` with four stacked concepts** — returned unrelated HMRC and
pensions cases. **Week 13's one-concept-per-query rule holds for a seventh run.**

**And its specific limit, recorded in the same breath as the find, because it bound a score this
week: tribunal evidence proves a penalty regime BITES; it never contains a buyer saying they would
pay for software.** That is exactly what held ID 030's demand at 3. **Rule: do not let penalty
evidence stand in for willingness-to-pay evidence.**

### ID 029 — week 19's single deciding question ANSWERED, in the row's favour. 12 → 13.

The question was whether Xero's UK payroll API exposes per-pay-item pension detail at the granularity
a corrected PAPDIS file needs. **It does, at line level.** The UK payroll Go SDK generated from Xero's
own OpenAPI spec defines **`DeductionLine` with `DeductionTypeID` and `Amount`** on the payslip,
fetched by `GET /Payslips/{PayslipID}`; deduction *types* carry a category plus flags for
pension-relatedness (calculation types FixedAmount / PercentageOfGross). The AU and NZ payslip pages
on `developer.xero.com` show the same shape. **So the flattening is a defect in the REPORT/EXPORT,
not in the data — which is the single most important thing to know about this row.** Feasibility
3 → 4, composite 12 → 13, joint ceiling with 025 and 017.

**Caveat recorded honestly: Xero's own UK Payslip documentation page never surfaced in four queries.**
The UK confirmation is SDK-level (spec-generated, reliable) plus a ~1,081-day-old third-party page.
Feasibility 4 not 5 because PAPDIS generation and per-provider upload rules remain real work.
**PensionSync price re-checked: still only "from £5+VAT/mo", undated, priced by scheme count. Week
19's pricing risk stands undiminished.**

### ID 028 — composite unchanged at 12, composition changed in BOTH directions. Took the dive slot.

- **Demand 3 → 4** on the tribunal evidence above, plus the mechanism confirmed from **TPR's own
  pages** rather than BrightPay's manual: five calendar months after the third anniversary of the
  duties start date, *"does not change according to the re-enrolment date you chose"*, due *"whether
  or not there is anyone to re-enrol"*, later cycles from the previous re-enrolment date.
- **Monetization 3 → 2, and this is the run's most uncomfortable finding: TPR already runs the alert
  service, free.** An initial letter *"some 8 months before the deadline"*, a second *"act now"*
  reminder ~3 months out, and **SMS reminders sent *"only where our records show they have yet to
  complete and submit their re-declaration"*.** A paid watchdog sells an alert the regulator gives away.
- **Whitespace held at 2, not cut to 1, for one reason: every TPR channel reaches the EMPLOYER, never
  the agent who files — and the tribunal record shows employers who received both letters still
  missed the deadline.** No priced direct competitor confirmed; an AccountancyManager query returned
  nothing about its deadline engine. **Unfinished: does AccountancyManager / Senta / Karbon
  auto-generate the AE re-declaration deadline?**
- **Dive slot resolved by rule, and week 19's new tie-break earned its keep on its first outing.**
  ID 028 and the new ID 030 tied at 12 with Whitespace 2 each (week 8's rule useless again); the
  secondary tie-break — demand strength, then recency — gave it to 028, 4 vs 3.

### ID 030 — the one new scored row. ERS annual-return watchdog, composite 12.

**The decisive fact is the exact inverse of ID 028's, which is why the two rows differ on
monetization: HMRC sends nothing.** Shoosmiths, flatly: *"HMRC do not send reminders or notices to
file in respect of these ERS annual returns."* Any UK company giving shares or options to an employee
or director must register each scheme and file by **6 July**, **nil return included**, with **no
small-company exemption**; £100/scheme automatic, +£300 at three months, £10/day after nine, up to
£5,000 for inaccuracy. *Talkative Ltd* lost pleading ignorance — *"neither ignorance of the law or
reliance on a third party is a reasonable excuse"* (s421JC(8) ITEPA).

**The product is DISCOVERY, not the calendar** — schemes take *"up to 2 weeks"* to go active and
*"the employer will need to register ALL schemes online before agents can view them"*, so the agent
is structurally blind until the client acts. Detection via the **free Companies House API** (SH01
allotments, confirmation-statement share changes). **Build-friendliness matches PAPDIS: HMRC
publishes full ODS technical notes per template** (`Other_Grants_V3`/`V4`, EMI, SIP, SAYE) and warns
that mismatched formatting *"will result in errors and the return won't upload"*.

**Competitor hunt ran before scoring — 11-for-11 — and it cut whitespace 3 → 2:** Vestd has an
accountants-facing page advertising that *"annual returns, EMI notifications and nil returns are
tracked against their actual deadlines"* with pre-filled data, from £25/mo per Software Advice.
**But a cap-table platform cannot track a scheme it does not hold** — that gap is the row.
**Demand held at 3 deliberately: adviser and law-firm commentary plus one tribunal case is NOT buyer
voice. No accountant was found saying they would pay. That is the row's first weakness to attack.**

### Five kills and one park. Padding was available and was not used.

1. **Xero AU BAS / activity-statement cluster — DEAD on a structural barrier that now generalises.**
   Four Not-in-pipeline ideas cluster here and Xero's answer looks like a gift
   (*"because the validation is triggered by the ATO's system, there's limited action we can take
   within Xero Tax"*, workaround *"lodge… through the ATO Portal"*). **But the Portal is free and
   programmatic lodgement needs ATO Operational Framework / SBR DSP certification.** **NEW STANDING
   RULE: an idea whose value is LODGING to a government endpoint is out of scope; only PRE-filing
   computation and POST-filing evidence are in scope.** This rule retroactively protects ID 027,
   ID 028 and ID 030, all of which stop short of filing.
2. **Mandatory payrolling of benefits in kind (UK, phase 1 from 6 Apr 2027) — DEAD. Statute-first
   failure number three in two runs.** Ten sources, **every one** an accountancy firm's or vendor's
   marketing post; the only quotable lines are advisers saying *"speak to your payroll software
   provider about its readiness"*. No voice, no priced pain, and IRIS/BrightPay/Sage must all ship it.
3. **Nursery / early-years funding headcount — DEAD, slot occupied.** Funding Loop states the gap in
   its own marketing and **already does the clever part via a Chrome/Edge extension**.
4. **Trust Registration Service annual declaration — DEAD on the penalty premise.** HMRC penalises
   only **deliberate** failures and **warns first**. No automatic penalty, no watchdog.
5. **Airtable multi-record PDF/report export — DEAD on an expired premise** (threads ~2,665 and
   ~1,270 days old; Interface printing has since shipped).
6. **PARKED, not scored: UK ATED relief-declaration watchdog.** Six domains in one query, a real
   penalty cascade (£100, £10/day to 90 days, then £300 or 5%), **a relief declaration required even
   at nil charge**, and the FTT rejecting both ignorance and proportionality on nil returns. **Parked
   because the competitor check FAILED ON QUERY CONSTRUCTION — it returned only US property-tax
   software (Drake $1,295/yr, Stessa ~$12–15/mo, Deduction $999/yr) and never reached the UK market.**
   **Lesson, and it is a rule: a null competitor result from a query that never reached the market is
   not whitespace.** Second open question: HM Land Registry CCOD licensing for commercial use.

### Channels and methods

- **Xero status-index mining with week 19's UI/DATA filter — ran on all four untried forums and the
  yield was near zero. The filter works; the seam is thinning.** Practice tools (29 Not-in-pipeline),
  Projects & tracking (7), Contacts & documents (19), Users & setup (12), Reports & tax (50),
  Invoices & quotes (56–61) were all indexed. **Almost everything is either UI-only** (single-screen
  client list, a built-in calculator, a notes column, bulk client reassign) **or already answered
  with "export the report to PDF/Excel"** — Xero's own stock reply, which pre-empts the external app.
  Only two data items looked addressable at all (a supplier-details report with emails/bank details;
  a repeating-invoices report) and both are worth ~£0. **Judgement: the Xero board is now a
  LOW-YIELD seam, not a dead one. Budget it two queries, not six, and prefer `940636-for-accountants-bookkeepers`.**
- **`site:reddit.com` returned ZERO Reddit results on two differently-phrased queries. THIS
  CONTRADICTS the week-16 "METHOD UNLOCK" entry in the backlog and that claim is now withdrawn:
  Reddit reachability under Mode B is INTERMITTENT, not unlocked.** Spend at most one query on it.
- **`community.gusto.com` — ZERO results.** The last-but-one untried sibling board; strike it.
  `community.godaddy.com` is now the only untried one.
- **`capterra.com` confirmed working a fifth run** — returned unprompted review text (*"being able to
  export GL items into excel or even pdf"*; *"I wish I could force the software to 'name' certain
  vendors the way I like"*). **The reliable fallback when a vendor board is dead.**
- **Chrome-extension takeover / retroactive-paywall method — FAILED A THIRD TIME; now RETIRED** as
  week 18 proposed. One useful mechanical fact explains why it can never work: a Web Store ownership
  transfer **keeps the same extension ID and users get no notice**, so there is no review-voice
  signal to find.
- **Verify a rival from its own docs — 3-for-3.** Vestd's own accountants page decided ID 030's
  whitespace, exactly as PensionSync's and BrightPay's did last run. **Still the highest-yield
  competitor technique in the project.**
- **Pricing/valuation anchors — SKIPPED this run, deliberately, for the first time in nine runs.**
  Run 19 reconciled the four-week "inconsistency" by unit conversion and the figures have not moved
  in two months; re-querying them is ritual. **Resume only if a listing-level datum appears or a
  priced competitor needs an anchor.** (The standing caveat is unchanged: still no listing-level data
  in nine runs; everything on file is asking prices or guide ranges.)

### Housekeeping

- **ID 003 RETIRED** (maker COGS, composite 12) on week 19's standing nomination. Score frozen,
  moved to `## Retired Rows`. **Next retirement candidate: ID 012** (Google review archive, 12,
  Feasibility 2 on a near-fatal Google API blocker) — **or ID 006** if the ARL enforcement premise
  is judged to have gone quiet.
- **ID 026 marked STALE**, exactly as week 19 predicted. Next Stale candidate: **ID 030 or ID 028**
  turn three weeks old in run 23, but both sit at 12 and so are above the threshold; realistically
  **no new Stale mark is due until a row at 11 ages**.
- **Active rows: 23** (+030, −003). **Ceiling: 13, now three-way** (025, 017, 029) — recovered from
  last week's reversal, and recovered on evidence rather than on a new row.
- **Report length: 1,490 words** against ~1,400, after four trim passes — **the first sub-1,500 report
  in four runs** (1,507 / 1,510 / 1,507 / 1,490). The remaining overage is almost entirely the
  this-week evidence table, where `wc -w` counts every pipe. **Next run: the brief requires a table
  there, so keep it but hold evidence cells to the two or three load-bearing quotes and let the
  backlog carry the full text — that is what bought the last 21 words.** No evidence was deleted to
  hit a number.

### Guidance for next week (run 21)

1. **STEP 0 first, always.** Two runs of ENOTFOUND; record which failure mode appears.
2. **ID 030 is the re-validation priority, and ONE question decides it: will an accountant pay?**
   The row's demand is 3 purely for want of buyer voice. Hunt it on `accountingweb.co.uk` Any Answers
   with defect-first phrasing (ERS registration friction, agent visibility, a missed 6 July), **not**
   on law-firm commentary, which is saturated and adds nothing. If no buyer voice exists, demand stays
   3 and the row should not be dived.
3. **The ATED park needs two cheap answers before it can be scored:** a **UK-phrased** competitor
   query, and HM Land Registry CCOD commercial-licence terms. **Do not score its whitespace on this
   run's null result.**
4. **Dive slot for run 21, if nothing new outranks it: ID 030 at 12** — the only never-dived row at
   12 once 028 is marked. Everything else never-dived sits at 11 and Stale.
5. **Do NOT re-check** ID 029, ID 028 (both just worked), ID 026, ID 027, ID 025, or anything Stale
   or Retired.
6. **Lead with the DEFECT, find the statute second.** Statute-first is now 0-for-5 across three runs.
   Defect-first produced ID 029 and ID 030's usable half.
7. **Use the new caselaw channel for DEMAND, never for willingness-to-pay.** One concept per query.
8. **Spend the Xero board budget down to two queries** and reallocate to `caselaw` + `capterra` +
   `accountingweb`. The three untried-board leads are now exhausted bar `community.godaddy.com`.
9. **Concentration risk — the honest read changed this run and should be stated, not just repeated.**
   Every row at 12+ is still UK/AU accounting compliance, and two non-accounting probes (Airtable,
   Chrome extensions) failed again, which is five consecutive failures for the brief's preferred
   categories. **But ID 030 and ID 028 both run on free public data with NO vendor API, so platform
   dependency — the risk that actually killed ID 011 — is down even though category concentration is
   not.** Keep spending two queries a run outside accounting, and **record the failure rate rather
   than quietly retrying**: at five-for-five, the honest conclusion may be that those categories do
   not support this evidence bar, and that is a finding worth writing up.
10. **Do not re-research** (additions this run): **Xero AU BAS / activity-statement lodgement cluster**
    (DSP certification), **mandatory BiK payrolling 2027** (vendor marketing only), **nursery funding
    headcount** (Funding Loop), **Trust Registration Service annual declaration** (deliberate-only
    penalties), **Airtable report export** (premise expired), **Xero OSS/IOSS filing** (Xero states
    HMRC provides no public API — confirms the existing crossed-out lead), **Chrome-extension
    takeover as a method** (retired, 0-for-3) — plus everything on the weeks 2–19 lists.
11. **Escalation, twentieth run — the Mode A need has SHRUNK, and that is worth saying.** Run 19's one
    concrete Mode A need was ID 029's API-granularity question; **it was answered this run under Mode
    B, from an SDK and a third-party reference.** The remaining fetch-only items are now minor:
    Xero's own UK Payslip page (to replace SDK-level inference with a direct read), HM Land Registry
    CCOD licence terms, and PensionSync's current price. **Mode B has now produced 20 consecutive runs
    of scorable output, a new primary-source channel, and the answer to the one question we said
    needed Mode A. The ask remains the fetch capability, but the case that the project is blocked
    without it is weaker this week than last.**
12. **The structural read at twenty runs.** Run 19 called the vein "a vendor DEFECT in a DATA EXPORT,
    with the statute as the reason anyone cares." **Run 20 adds the complement, because ID 030 has no
    vendor in it at all: a STATUTORY DUTY WITH NO REMINDER AND A DISCOVERY PROBLEM.** ID 028 and
    ID 030 are the same shape mirrored — one has a regulator that reminds the wrong person, the other
    a regulator that reminds nobody. **The second is the better product and it scored lower, because
    the thing this project still cannot find is anyone saying out loud that they would pay. Twenty
    runs in, that is the binding constraint — not access, not channels, not scoring discipline.**

---

## 2026-12-07 (run 21) — Mode B. A deep dive published last week was reversed by one query.

**STEP 0 — WebFetch re-checked first, before any research. BLOCKED.** `example.com` and
`en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND`. **Mode B, run 21 of 21. The block is
PERSISTENT and the failure mode has now been ENOTFOUND (not 403) for THREE consecutive runs** — i.e.
DNS-level refusal by the egress allowlist, stable. No retries, no curl, no direct HTTP.

### The headline: ID 028 was deep-dived on 2026-11-30 and is dead by 2026-12-07.

Week 20 left exactly one question open on it: *"does AccountancyManager / Senta / Karbon
auto-generate the AE re-declaration deadline?"* **The answer came from a direction I was not
looking in — not the big suites, but two small purpose-built rivals that state the feature in their
own marketing.** `deadlio.com`: *"set Auto-enrolment to Enrolled, enter the Duties start date and
the Last re-declaration submitted. Deadlio calculates the next re-declaration deadline"*, and
records completion to roll the client into the next cycle. `remindoo.co`: *"automated pension
workflows designed to track staging dates and re-enrolment windows."* **Both are ACCOUNTANT-facing,
which destroys the single argument that held ID 028's whitespace at 2 last week** (that every TPR
channel reaches the employer, never the agent who files). Whitespace 2 → 1, composite 12 → **11**,
verdict do not build. Demand stays 4 — the tribunal evidence is untouched.

**METHOD FAILURE, stated plainly because it cost a dive slot.** I searched for the feature *inside
the incumbents I could name* and never searched for a *small purpose-built rival*. The query that
found it was the duty name plus deadline-tracking language, not a vendor name.
**NEW STANDING RULE: before scoring whitespace, query the DUTY DIRECTLY ("<duty name>" + software /
tracked / calculates), not only the incumbents by name.** This rule is now the project's cheapest
protection against a wasted dive, and it also capped ID 031 this same run.

### ID 030 — week 20's one deciding question ANSWERED in the row's favour. 12 → 13, and it took the dive.

The question was whether PRACTITIONER voice exists or only law-firm commentary. **It exists, and
`accountingweb.co.uk` Any Answers produced it on the first defect-first query.**
`/any-answers/submitting-an-ers-return`: a poster blocked by the client's own login loop; the client
*"must also notify HMRC of the scheme through their Gateway account, or the agent's online authority
won't show the scheme"*; postal activation codes add delay; **"around 45 days to sort out."**
`/any-answers/ers-registration`: the employer company must register; HMRC guidance and helplines
*"unhelpful."* A third thread: clients who *"run several scheme types and lose the paperwork."*
Second independent domain on agent blindness: **Crowe** — *only the company can register a plan;
ERS agents can only view registered plans*. Demand 3 → 4, composite **13**.

**Best new fact about the row: ICAEW confirms EMI options not notified by 6 July LOSE EMI STATUS
ENTIRELY** — a consequence far worse than £100 and purely a discovery failure. Registration lead
time re-confirmed from two further domains (*"up to 10 days"*, *"several weeks for first-time
filers"*), tightening week 20's *"up to 2 weeks."*

**Pre-dive competitor check ran — 12-for-12 — and found a SECOND incumbent on the generation half:
Carta** fills the ODS from cap-table data and emails it (*"review it, add any missing information
and then upload it to HMRC"*). With Vestd from week 20 that is two cap-table platforms doing the ODS
work. **Whitespace HELD at 2, not cut, because the row was already repositioned as DISCOVERY-first
and neither rival can see a scheme it does not hold — but the ODS half is now commodity and must be
treated as such.** Monetization HELD at 3 deliberately: **the loudest pain practitioners voice is
HMRC authorisation plumbing, which no software can fix.** That is the row's uncomfortable fact.

### ATED park CLOSED — both week-20 blockers answered, scored as ID 031 at 11.

1. **CCOD licensing — answered, and it is a real negative.** GOV.UK: the dataset (now *"UK companies
   that own property in England and Wales"*) is free *"for non-commercial use"* and **"A commercial
   licence is required to use the data in a product or service that is sold"**, with a 3-month
   exploration licence. A third-party licence summary adds Royal Mail / Ordnance Survey address
   restrictions, HMLR audit rights, end-user records for 12 months, and no direct marketing.
   **This is the sharp contrast with ID 030's free Companies House API: the duty-detector half
   carries a licence a non-technical founder must sign and be audited against. Feasibility 3.**
   (Conflicting OGL-v3 claim on `landregistry.company` — official pages contradict it; ignore.)
2. **Competitor query, UK-phrased this time — reached the right market and found NO ATED tool.**
   **But whitespace was scored 2, not 3**, because the same run discovered the Deadlio / Remindoo /
   PracticeSoft / ZenWorkflow class of cheap UK deadline engines with **unverified ATED coverage.**
   Week 20's rule cuts both ways: a null is not whitespace until the right rivals have been asked.
   **This is the new standing rule doing useful work on its first outing.**
3. **Strongest dimension is pricing, and it is real:** £175 ex VAT / 1 property, £275 / 2, £400 / 3
   (`meritaccountants.co.uk`); £250 + VAT per return + £70 per property (`searsaccountants.co.uk`);
   UK per-return software at £39–£42 and £99 for 10 credits. **Demand held at 3: adviser blogs plus
   two tribunal cases are not a buyer.** Tribunal channel worked again — *D & G Thames Ditton*
   [2020] UKFTT 489 (325 days late, unawareness no excuse), *Derrida Holdings* [2023] UKFTT 715.

### Two other new rows, and the non-accounting streak finally broke.

- **ID 032 (11) — browser extension lifting tenant/general ledgers out of Buildium and MRI Palace.
  First row in six runs from a category the brief PREFERS.** `capterra.com` produced the complaint
  repeatedly across *different pages* of one product's reviews — *"Cannot export Tenant Ledgers to
  Excel"*, data tables *"only to PDF"*, *"many data table cannot be imported or exported"* — plus an
  independent product, MRI Palace: *"cannot export to excell in liquid"*. **The API route is priced
  out and that is why it must be an extension: Buildium's Open API *"needs a Premium Subscription"*
  at ~$400/mo while the complaining buyer is on the $62 tier** — the ID 011 platform-dependency
  shape exactly. Capped at 11 by three honest counterweights: two other reviewers say reports *do*
  export to Excel (premise partly conflicted), DOM scraping breaks on vendor UI changes, and the
  revenue data below.
- **ID 033 (10) — payroll migration YTD extractor. Recorded as a negative finding.** Vendor-admitted
  defect, which is this project's best evidence pattern: BrightPay's own support says there is
  *"currently no dedicated 'export for migration'"*; `wemigrate.co.uk` says PAYE-Master *"has no
  bulk export, so reports have to be exported one at a time."* **Killed by the second source being
  the competitor** (WeMigrate sells exactly this) plus IRIS's own Payroll Upgrade Tool, and by
  one-time-per-client revenue with no published price. Do not re-research.

### Channels and methods

- **`accountingweb.co.uk` Any Answers remains the single best channel in the project, and the
  defect-first phrasing is why it worked.** The query that produced ID 030's voice named the
  artefact and the failure, not the topic. **One concept per query held for an eighth run.**
- **`capterra.com` confirmed working a SIXTH run**, and this time it produced the same complaint from
  several independent reviewers of one product — strong enough to carry a row. **It is no longer
  just the fallback when a vendor board is dead; it is the best non-accounting channel available.**
- **`caselaw.nationalarchives.gov.uk` + `bailii.org` worked again** (ATED cases). Week 20's limit
  held: it proves a regime bites, never that a buyer exists.
- **Willingness-to-pay exact-phrase hunting — FAILED, and the failure is informative.** *"I would
  happily pay"* / *"I'd pay for a tool"* + bookkeeper returned **zero forum voice** and only vendor
  pages (reconciliation tools $49–$710/mo, a $39 template kit). **Under Mode B the phrase surfaces
  SEO pages quoting it, not people saying it. Do not repeat in this form.** If Mode A ever returns,
  this is the single highest-value thing to point it at: Reddit r/bookkeeping and r/Accounting.
- **`indiehackers.com` returned REAL founder numbers, and they are sobering for the brief's
  preferred categories:** **$60 MRR at 20,000 users**, **$22/month**, **$36 MRR after two years
  part-time**. The big figures in the same results (5-figure MRR, $10k MRR) came from a
  newsletter-backed ecosystem and a podcast summary, not founder data. **RULE ADDED: a
  browser-extension row carries Monetization 2 by default unless a price anchor is actually found.**
- **Xero board — NOT queried this run, for the first time.** Week 20 cut its budget to two queries
  and called it a low-yield seam; those two queries were reallocated to accountingweb and capterra,
  and both produced rows. **Judgement: the reallocation was correct. Keep the Xero board at zero to
  two queries.**
- **Pricing/valuation anchors — skipped for a second run, deliberately.** Still no listing-level
  acquisition data in ten runs; everything on file remains asking prices or guide ranges. Resume
  only if a listing-level datum appears. (ID 031 needed price anchors and got better ones from
  accountancy-firm fee pages than any marketplace query has produced.)

### Housekeeping

- **ID 012 RETIRED** on week 20's standing nomination (Google review archive, 12, Feasibility 2 on a
  near-fatal Google API blocker). Score frozen; moved to `## Retired Rows`.
  **Next retirement candidate: ID 006** (ARL / click-to-cancel, 12, dived twice, premise gone quiet)
  — **or ID 027** if its 12 is not defended.
- **No new Stale marks were due.** ID 028 turns three weeks old in run 23; ID 027 is three weeks old
  but sits at 12, above the threshold. **First realistic Stale candidate: ID 028 in run 23.**
- **Active rows: 25** (+031, +032, +033, −012). **Ceiling: 13, now FOUR-way** (030, 029, 025, 017).
  **Rows at 12: just two** (027, 006) — the thinnest the 12-band has ever been.
- **Report length: 1,516 words** against ~1,400, after two trim passes (previous runs: 1,507 /
  1,510 / 1,507 / 1,490). The two required tables carry roughly 115 pipe-"words" of the count.
  No evidence was deleted to hit a number.

### Guidance for next week (run 22)

1. **STEP 0 first, always.** Three runs of ENOTFOUND; record the failure mode again.
2. **APPLY THE NEW RULE BEFORE SCORING ANYTHING: query the duty/defect name directly plus
   "software" / "tracked" / "calculates".** It killed ID 028 and capped ID 031 in one run. Run it
   against **ID 031 (does Deadlio or Remindoo carry ATED?)** and **ID 027 (does any tool recompute
   CIS300?)** — ID 027 is now one of only two rows left at 12 and has never had this test.
3. **ID 030 is dived; do NOT re-dive it.** Its one open question is commercial, not research:
   whether the duty is frequent enough per practice to carry a subscription. If a way exists under
   Mode B to count how many small UK companies register an ERS scheme a year, that is worth a query.
4. **Dive slot for run 22: nothing is eligible unless a new row scores 12+.** Every row at 13 is
   dived, both rows at 12 are dived, and everything never-dived now sits at 11 or below. **Say so
   plainly rather than padding a dive** — run 14 set that precedent and it was right.
5. **Do NOT re-check** ID 030, ID 028, ID 029, ID 031, ID 033 (all just worked or just closed), or
   anything Stale or Retired.
6. **Lead with the DEFECT, find the statute second.** Defect-first is now 3-for-3 across two runs
   (029, 030's usable half, 032). Statute-first remains 0-for-5.
7. **Spend the non-accounting budget on `capterra.com`, not on new channels.** It produced the first
   preferred-category row in six runs by showing the same complaint from multiple reviewers of one
   product. **Query shape that worked: `site:capterra.com` + "cannot export" / "no way to export" +
   a vertical.** Repeat it on untried verticals (veterinary and childcare returned nothing this run
   — try salon, gym, dental, self-storage, funeral homes).
8. **Do not re-research** (additions this run): **Companies House / CIC / charity late-filing
   deadline watchdog** (closed category: PracticeSoft, ZenWorkflow, AccountancyManager, Zoho, Glide,
   a free FD4Cast tool, and AccountingWEB's own Excel how-to), **generic practice deadline tracking**
   (same), **Buildium API-based SaaS** (Premium ~$400/mo), **payroll migration YTD** (ID 033,
   verdict no), **willingness-to-pay exact-phrase queries** (method failed) — plus everything on the
   weeks 2–20 lists.
9. **Escalation, twenty-first run — the Mode A need is now a single named target, and it is not a
   document.** Run 20 reduced the fetch-only list to three minor items; two of them (CCOD licence
   terms, an ATED competitor read) were answered this run under Mode B. **What Mode B demonstrably
   CANNOT do is surface a person saying they would pay** — the exact-phrase method failed outright
   this week. **So the ask is now specific: fetch access to Reddit (r/bookkeeping, r/Accounting) and
   Hacker News threads, to attack the one constraint 21 runs have not moved.** Everything else the
   project needs, Mode B has supplied.
10. **The structural read at twenty-one runs, and it has changed.** Runs 19–20 described the vein as
    a vendor defect in a data export, or a statutory duty with no reminder and a discovery problem.
    **Run 21 adds the thing that actually decides these rows, and it is not the vein: it is how fast
    a competitor can be found.** ID 028 died in one query a week after being dived; ID 031 was capped
    by the same query shape; ID 030 survived only because its rivals are structurally blind to the
    thing it detects. **The scarce resource in this project is not demand evidence and not build
    feasibility — it is DEFENSIBILITY, and the cheapest test of it is reading a rival's own
    marketing. That test is 5-for-5 and should run BEFORE a row is scored, not before it is dived.**

## 2026-12-14 (run 22) — Mode B. One row, killed on arrival by the rule installed last week; a new vendor board opened.

**STEP 0 — WebFetch re-checked first, before any research. BLOCKED.** `example.com` and
`en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND`. **Mode B, run 22 of 22. The block is
PERSISTENT and the failure mode has been ENOTFOUND (not 403) for FOUR consecutive runs** — DNS-level
refusal by the egress allowlist, stable and unchanging. No retries, no curl, no direct HTTP.

### The headline: run 21 predicted run 22's shape exactly, and it was right on both counts.

Run 21 said (a) the dive slot would have **zero eligible candidates unless a new row scored 12+**,
and (b) the scarce resource is **defensibility, testable by reading a rival's own marketing**. Both
held. **One new row cleared the evidence bar; it scored 11; the slot stayed empty.** Said plainly
rather than padded — run 14's precedent, now applied for the third time.

### ID 034 — cleared the bar on four domains and died to the week-21 rule on the same day.

MYOB AccountRight job-costing reporting. **Demand 4 and of the best available kind:** a MYOB
moderator conceding a limit *in writing* (*"the report won't list each item separately if the same
Account/Job is used"*), a user calling it *"a big problem"* and a **regression** (*"old versions of
MYOB allowed this detail"*), a forum reply stating *"no such animal in MYOB reports"* for
missing-job-code listing, and — the strongest single signal — **a user who built their own Excel
report as a workaround**. Second and third domains from `capterra.com` (*"comes up short and becomes
a limiter for the company"*, *"just getting basic reports is nigh impossible"*) and `techradar.com`.

**Then the defect-direct query found BI4Cloud — which MYOB's own forum reply recommends inside one
of these very threads — doing job analysis, actuals-vs-budget, WIP and detailed job P&L at A$20–40/mo.
Whitespace 1. Composite 11. Do not build.** Plus MYOB's own Ostendo / Exo / Advanced ladder.

**The rule is now 3-for-3 at changing an outcome** (killed 028, capped 031, killed 034) and it has
never once been wasted. **It should remain the first query asked about any candidate, before scoring.**

### NEW CHANNEL — `community.myob.com` works, and it is the first new vendor board since Xero went quiet.

Behaves like the Xero board at its best: real user text, moderator replies conceding limits, an
`/idea/` namespace with comment threads, staff-suggested workarounds. **Buyer is the AU/NZ bookkeeper
and small-trades operator — a market barely touched, reachable WITHOUT the UK statutory framing that
has dominated runs 16–21.** Two cautions learned the hard way:

1. **Much of the text is OLD** — some `/idea/` comments are nine years old, and the Excel-export
   defect that first surfaced the channel was **already fixed** (~98 days ago). **Date-check first.**
2. **`community.myob.com` and `myob.lithium.com` are the same board on two hostnames and do NOT
   count as two independent domains.** ID 034 only cleared the bar once Capterra and TechRadar were
   added. Do not let a mirror pair look like corroboration.

### ID 027 defended its 12 — the only row to gain standing this run.

Run 21 named this test and it was run. **No tool recomputes the CIS300 before filing.** Two honest
counterweights recorded: **Xero's own CIS audit report** *"breaks down how the figures in a monthly
return are made up"* with bill drill-through (`blog.xero.com`), and **Maxton Software**'s *"CIS 300
Monthly Return Online Filing"* module (a filer, not a checker). **Whitespace held at 3** — neither
recomputes independently nor flags the materials-only omission, which is the row's actual artifact.
Also re-confirmed: filing CIS direct to HMRC needs **Xero's paid CIS contractor add-on**.

### Channels and methods

- **Capterra's untried-vertical list from run 21 is now EXHAUSTED and mostly negative.** Salon
  (**dead** — DaySmart advertises export; *"my client database was easy to transfer"*), gym (**dead**
  — closest is a *deletion* complaint, not export), veterinary / childcare / funeral (**no
  individual voice**, only a category aggregate). **Dental was the exception and had the best
  multi-product voice of the sweep — and was killed on BRIEF SCOPE: the reports are patient and
  marketing lists, i.e. PHI / HIPAA, which the brief excludes.** Good evidence does not override scope.
- **A category average is not a complaint.** Veterinary *Data Import/Export 3.3/5* is an aggregate.
  **Never score one.** Recorded because it was briefly tempting.
- **Statute-first is 0-for-6.** The UK mandatory-payrolling-of-BiK dual-running year (Phase 1
  6 Apr 2027: cars, car fuel, vans, van fuel, medical; most of the rest 6 Apr 2028; loans and
  accommodation stay on P11D; July 2027 double Class 1A overlap) has **excellent structure, fixed
  dates, and zero buyer voice** — `gov.uk`, Big-4, law firms and payroll vendors only. Two
  accountingweb nodes exist but **neither surfaced as Any Answers practitioner text**, which is the
  only accountingweb content that has ever carried a row. **Parked. This is now a rule, not a trend.**
- **`accountingweb.co.uk` Any Answers — queried and MISSED this run**, for the first time in several
  runs. The two attempts (a generic spreadsheet-workaround probe and a BiK probe) both returned
  *articles* rather than Any Answers threads. **Diagnosis: both queries named a TOPIC, not an
  artefact-plus-failure.** Run 21's own lesson, not followed. The defect-first phrasing is what works.
- **`site:` operators are being ignored by the search tool**, consistently, all run. Site-scoping
  must be done by putting the hostname in the query as a plain term and filtering results by hand.
- **The ID 031 ATED defensibility test was run and came back INCONCLUSIVE** — nothing at all on
  Deadlio or Remindoo. **The OR-form query is what failed; query each product name singly.** ID 031's
  whitespace 2 stands as a cautious, untested score. Low priority at 11.
- **Pricing/valuation anchors — skipped a third run, deliberately.** Still no listing-level data in
  eleven runs. The useful price anchors again came from product listings (BI4Cloud A$20–40/mo, MYOB
  tier gating A$35 / A$11), not marketplaces.

### Housekeeping

- **ID 030's Status cell CORRECTED.** Run 21 dived it and wrote the Deep Dive History row but never
  updated the Status cell. Now reads **Strengthened + Deep-Dived (2026-12-07)**. **Lesson: write the
  dive into BOTH places in the same edit.**
- **No new Stale marks.** ID 028 is three weeks from first-seen but received fresh evidence on
  2026-12-07, so it is not stale by the "no fresh evidence in 3+ weeks" reading. **It becomes due in
  run 23 if untouched.** ID 027's 12 was defended, so **run 21's retirement nomination resolves to
  ID 006** (click-to-cancel, dived twice, premise gone quiet) — carried forward, not executed, since
  it was not tested this run.
- **Active rows: 26** (+034). **Ceiling: 13, still four-way** (030, 029, 025, 017), unmoved for four
  runs. **Rows at 12: still two** (027, 006). **The entire top 10 is dived.**
- **Report length: ~1,320 words** against ~1,400 (previous runs: 1,516 / 1,507 / 1,510). Shorter
  because there was genuinely less to report. No evidence was cut to hit a number.

### Guidance for next week (run 23)

1. **STEP 0 first, always.** Four runs of ENOTFOUND; record the failure mode again.
2. **SPEND THE RUN ON `community.myob.com`, three to four defect-first queries, DATE-FILTERED.** It
   is the best new channel in six runs and only one seam of it (job costing) has been worked. Try
   inventory/stock, multi-currency, bank feeds, and the `/idea/` namespace sorted by votes.
   **Check the thread date before scoring anything, and never count the lithium mirror as a second domain.**
3. **Run the defect-direct defensibility query BEFORE scoring, on every candidate.** 3-for-3 at
   changing an outcome. This is the cheapest protection the project has.
4. **Fix the accountingweb query shape.** Name the **artefact plus the failure**, never the topic.
   The two misses this run were both topic-shaped. This channel is still the project's best and it
   was wasted, not exhausted.
5. **Dive slot for run 23: eligible only if a new row reaches 12.** Everything 12-and-above is dived
   and everything never-dived is 11 or below. **Say so plainly rather than padding** — third time.
6. **Do NOT re-check** ID 034, ID 027, ID 030, ID 029, ID 031, ID 028, ID 033, or anything Stale or
   Retired. **Do not re-research** the MYOB job-P&L / job-analysis half (BI4Cloud owns it), **dental
   export tooling** (HIPAA, out of brief scope), **salon / gym / veterinary / childcare / funeral
   verticals** (closed), **BiK mandatory payrolling** (parked, statute-first), **self-storage
   multi-site BI** (incumbent vendors sell it) — plus everything on the weeks 2–21 lists.
7. **Abandon the Capterra untried-vertical method; it is spent.** Five verticals closed this run for
   one brief-ineligible hit. Capterra remains useful as **corroboration for a defect found
   elsewhere** — that is how it earned its place on ID 034 — not as a prospecting channel.
8. **Escalation, twenty-second run — unchanged and still a single named target.** Mode B has supplied
   everything else; what it cannot do is **surface a person saying they would pay.** The ask remains
   **fetch access to Reddit (r/bookkeeping, r/Accounting) and Hacker News threads.** Four runs of
   identical DNS-level failure suggests the allowlist needs a deliberate change, not a retry.
9. **The structural read at twenty-two runs.** Run 21 said the scarce resource is defensibility. Run
   22 adds **where defensibility actually goes to die: the incumbent's own ecosystem.** ID 034's
   killer was recommended by MYOB's own moderator; ID 028's killers were purpose-built rivals; ID
   027 survives only because no one has built the recompute. **The question to ask of a candidate is
   no longer "is there a complaint?" but "has the platform vendor already pointed its users at
   someone else's answer?"** On a vendor board, that answer is often sitting in the same thread as
   the complaint — which makes it cheap to find, and means it should be read before the row is scored.

## 2026-12-21 (run 23) — Mode B. The 13 ceiling broke: a composite 14, and the first candidate ever to survive the defensibility test.

**STEP 0 — WebFetch re-checked first, before any research. BLOCKED.** `example.com` and
`en.wikipedia.org` both failed with `getaddrinfo ENOTFOUND`. **Mode B, run 23 of 23. The block is
PERSISTENT and the failure mode has been ENOTFOUND (not 403) for FIVE consecutive runs** — DNS-level
refusal by the egress allowlist, stable and unchanging. No retries, no curl, no direct HTTP.

### The headline: run 22's prediction was wrong, and being wrong is the finding.

Run 22 said the dive slot would be eligible "only if a new row reaches 12" and implied, after three
empty slots, that none would. **A new row reached 14.** ID 037 — the MTD for Income Tax "year-end
items" register and quarter-to-annual reconciliation workpaper — is **the project's first composite
14**, breaking a four-way 13 ceiling (030, 029, 025, 017) that had stood unmoved for five runs.
**The lesson is about where it came from, not that it exists: it came from the ONE channel run 22
diagnosed as "wasted, not exhausted," using the query shape run 22 prescribed and run 22 itself
failed to apply.**

### THE METHOD FIX THAT WORKED — accountingweb, artefact-plus-failure, finally executed.

Run 22's guidance #4 said: name the **artefact plus the failure**, never the topic. Run 22's own two
attempts were topic-shaped and missed. **This run's first accountingweb attempt was ALSO topic-shaped
("spreadsheet reconciliation doesn't match") and ALSO missed** — the identical error, a third time.
**The second attempt named the artefacts (`P11D`, `CT600`) plus the failure (`won't let me` / `no way
to`) and it returned the whole MTD vein in one query**, including the headline that became ID 037:
*"MTD software blind spot creates year-end headache for firms"*. **The shape that works is a NOUN a
practitioner handles plus the VERB of its failure. Topic nouns return articles; artefact nouns return
the artefact.** Three runs of evidence now support this; stop re-learning it.

### ID 037 — why it scored 14, and where it is deliberately under-scored.

**Demand 4.** The defect is structural, not a vendor bug: quarterly updates carry **summary totals
only**, so year-end items have nowhere to live. AccountingWEB states the mechanism (*"it creates a
major blind spot for the annual tax return"*) and proposes the fix (*"a clearly labelled 'year-end
items' category"*); `allinaccountancy.co.uk` quantifies it (**39%** of approved software cannot file
the year-end report, **1 in 10** has no year-end functionality); `litrg.org.uk` corroborates
independently and non-commercially. Buyer distress is quantified too: only **25%** of firms surveyed
fully covered their time in fees, and an attendee asking *"how to create 25 to 40% more work
capacity."* **Not 5, because the practitioner-voice leg is TITLE-ONLY AND UNREAD** — see below.

**Whitespace 3 — and this is the first MIXED defensibility verdict in the project's history.** Against:
ICAEW confirms recognised software performs the year-end adjustment-and-file step. For: **MTD
Companion's own FAQ concedes *"the company doesn't currently export working papers from the app"***,
and **TaxCalc's MTD Quarterly Filer stops at quarterly updates**, with the final position computed in
a separate product. **The workpaper layer between the quarterly filer and the return producer is
nobody's product.** Not 4, because TaxCalc and MTD Companion sit directly adjacent, and Xero
Workpapers / Silverfin-class products were never ruled out this run.

**Feasibility 4 — the strong leg, and it is strong for a structural reason worth generalising.** The
tool **deliberately does not file**, so it needs no HMRC recognition. *Not being recognised is the
design, not a limitation* — it is simultaneously what keeps the row inside this brief's
no-regulatory-hurdle rule and what the incumbents cannot copy without conceding their quarterly data
is incomplete. **This is a new pattern: in a regulated vein, the defensible product is often the one
that refuses to touch the regulated act.**

**Monetization 3.** Real anchors, all seen this run: Clearbooks **£3/client/mo** and **£50/mo**
unlimited, Xero Simple **£7/mo**, QuickBooks Ledger **£3+VAT/mo**, Dext Solo **£12.50/mo per five
licences**, AATAX **£5/client/YEAR**, bridging **£10–£20/mo**. Band: **£3–£7/client/mo**. Capped at 3
because it is a companion tool competing for a slice of an already-thin per-client budget.

### The defensibility rule is 5-for-5, and the mixed verdict is the new signal.

Pointed at all three candidates **before** scoring, as run 22 required. It **killed ID 035** (MYOB's
free Company Data Auditor already detects the inventory imbalance — the sellable half is the vendor's,
in the box), **killed ID 036** (Xero already ships the `Sent To Fund` receipt date, *and* the ATO
supplies an error-based safe harbour that removes the need to monitor at all), and **returned mixed on
ID 037**. **New refinement: a clean PASS has never once happened in five uses. If a candidate appears
to pass cleanly, the search was too shallow — look harder. A mixed verdict is the best realistic
outcome and is the one to chase; a clean kill ends the row cheaply.**

### Channels and methods

- **`community.myob.com`, run 22's headline recommendation — WORKED AS A CHANNEL, YIELDED NO ROW
  WORTH BUILDING.** All four prescribed seams were run. **Inventory** produced ID 035 (10, killed).
  **Bank feeds — dead:** it is a support process, not software (moderators route every case to a
  ticket; hiding is built in; duplication is attributed to user allocation sequence). **Multi-currency
  — dead at the platform:** *"importing foreign currency sales-based transactions is not a feature of
  the product"*, and the API refuses foreign-currency payments; a third party cannot route around a
  closed import path. **`/idea/` sorted by votes — METHOD FAILED:** the search tool returns no live
  sorted listing, and the closest hit was **11 years old with 14 votes**. **Verdict: the MYOB board is
  real but worked out for now. Cut to zero-to-one query, like the Xero board before it.**
- **NEW CHANNEL — `community.servicem8.com` + `developer.servicem8.com/discuss` work under Mode B.**
  Second new vendor board in two runs, same AU/NZ trades buyer. Real quotable asks (*"The only export
  that is currently available is in the reporting section and doesn't give us the required
  information"*; MYOB export truncating at 255 characters). **Not scored:** ServiceM8's own Advanced
  Reporting Pack already ships Job List and Client List CSV exports, and the invoice-export thread is
  **~5 years old**. The surviving sliver is that no result described an *invoice-level* export.
- **Willingness-to-pay is now 0-for-3 under Mode B and the method is RETIRED.** The Chrome Web Store
  review probe returned only paywall grumbles (*"the paywall is bait"*; a developer retorting *"For
  those who gave one star, it is because they didn't want to pay for it"*). Zero business users naming
  a price. Three different attack routes have now failed: exact-phrase, forum text, review sites.
- **Payday Super is a clean worked example of defect-first beating statute-first.** Leading with the
  *defect* (clearing-house lag) found real user voice on two domains in one query — where six
  statute-first attempts have found none. **Defect-first is now 5-for-5; statute-first stays 0-for-6.**
- **Pricing anchors — the standing marketplace item is skipped a FOURTH run, and should now be dropped
  from the weekly list.** Twelve runs have produced no listing-level acquisition datum. **Every useful
  anchor this project has ever found came from a competitor's published price page** — ID 037's £3–£7
  band is the clearest yet. Rename the standing item "competitor list prices" and stop asking Flippa.

### Housekeeping

- **ID 028 MARKED STALE.** Two readings of the rule were in conflict (first-seen: four weeks, due now;
  last-evidence: two weeks, due run 24). **Resolved on first-seen, because the row is a flat
  do-not-build either way.** Recorded so this is not re-litigated a third time.
- **ID 006 remains the standing retirement nomination**, carried forward untested for a third run.
- **Active rows: 28** (+035, +036, +037). **Ceiling: 14, held alone by 037.** Rows at 13: four. Rows
  at 12: two (027, 006). **The top 11 is now entirely dived.**
- **Report length: 1,518 words** against ~1,400 (previous runs: ~1,320 / 1,516 / 1,507 / 1,510), after
  one trim pass. The two required tables carry roughly 120 pipe-"words". No evidence was cut.

### Guidance for next week (run 24)

1. **STEP 0 first, always.** Five runs of ENOTFOUND; record the failure mode again.
2. **FIRST TASK, ahead of all new research: open the four UNREAD AccountingWEB Any Answers threads
   behind ID 037** — `mtd-chaos`, `another-mtd-question`, `node/225840` (*"MTD for Income Tax Beta -
   Be aware"*), `mtd-how-is-it-going-to-work`. **ID 037's 14 currently rests partly on trade
   journalism, which run 22's own rule warns against. If they corroborate, Demand 4 → 5 and the row
   is a 15. If practitioners shrug the gap off as a 2028 problem, Demand → 3 and it falls to 13.**
   Query the thread TITLE as a plain phrase plus a defect term — never the topic.
3. **Use the artefact-plus-failure shape on EVERY channel, not just accountingweb.** A noun a
   practitioner handles plus the verb of its failure. It is now 3-for-3 where applied and 0-for-3
   where a topic noun was used instead — including this run's own first miss.
4. **Run the defect-direct defensibility query BEFORE scoring, on every candidate.** 5-for-5. **Treat
   a clean pass as evidence of a shallow search, not of a clear field.**
5. **Do NOT re-dive ID 037.** Its open question (#2) is an evidence question, not a dive question.
   Its commercial question — whether firms will buy before the 31 Jan 2028 return forces them to — is
   not answerable by research.
6. **Do NOT re-check** ID 035, ID 036, ID 037, ID 034, ID 027, ID 030, ID 029, ID 031, ID 028, ID 033,
   or anything Stale or Retired. **Do not re-research** MYOB bank-feed duplicates, MYOB
   multi-currency, MYOB `/idea/` vote-sorting, simPRO/Tradify price-increase refugees, ServiceM8's
   generic job/client export, Payday Super receipt monitoring, MYOB inventory out-of-balance — plus
   everything on the weeks 2–22 lists.
7. **Cut `community.myob.com` to zero-to-one query.** All four prescribed seams are worked; it
   followed the Xero board's arc in a single run. **`community.servicem8.com` gets two queries max,
   invoice-level only, date-checked.**
8. **Escalation, twenty-third run — unchanged, and now with a sharper justification than ever.** Mode
   B has supplied everything else; what it cannot do is **surface a person saying they would pay** —
   now **0-for-3 across three distinct methods**, and the precise reason ID 037 scores 3 on
   Monetization rather than 4. The ask remains **fetch access to Reddit (r/bookkeeping, r/Accounting)
   and Hacker News threads**. Five runs of identical DNS-level failure means the allowlist needs a
   deliberate change, not a retry.
9. **The structural read at twenty-three runs, and ID 037 adds the missing third term.** Run 21: the
   scarce resource is **defensibility**. Run 22: defensibility dies in **the incumbent's own
   ecosystem**. **Run 23: the way to survive that ecosystem is to build the thing the incumbent
   cannot build without admitting a defect.** TaxCalc and MTD Companion cannot ship a
   quarter-to-annual reconciliation workpaper without conceding that their quarterly data is
   incomplete for the annual return — which is why the gap is still open two years after everyone
   involved could see it coming. **The question to ask of a candidate is now third-order: not "is
   there a complaint?", not "has the vendor pointed users elsewhere?", but "would building this
   require the incumbent to admit something it would rather not?" A yes there is worth more than any
   amount of complaint volume.**

---

## 2026-12-28 — run 24

### Mode: **B** (WebFetch UNAVAILABLE — sixth consecutive run)

Step 0 was run before any research, as required. `https://example.com` and
`https://en.wikipedia.org/wiki/Main_Page` **both failed with `getaddrinfo ENOTFOUND`** — DNS-level
refusal by the session's network allowlist, not a 403 and not a site error. Per the brief: no
retries across the session, no curl/direct-HTTP fallback, WebSearch-only throughout. **The failure
mode is now identical six runs running, which rules out intermittency: this is a standing
configuration, and it will not resolve without a deliberate allowlist change.**

### The run in one line

**Zero new rows, four kills, one salvage, and the project's first composite 15.** The priority task
was worth more than all five new veins combined.

### The priority task succeeded, and the method that did it is reusable

Run 23 shipped ID 037 at 14 while recording its own biggest caveat: the practitioner-voice leg was
**title-only and unread**, leaving the project's best row carried partly on trade journalism. Run 23
predicted the row would go to **15 if the threads corroborated and 13 if practitioners shrugged**.
They corroborated. **Demand 4 → 5, composite 15 — the first in the project's history.**

**The threads did better than corroborate: they produced a sharper defect than the one run 23
scored.** Run 23's thesis was that year-end *items* have nowhere to live. The practitioner text says
the recognised software's year-end facility handles **tax** adjustments but *"don't seem to include
routine accounting adjustments like accruals and prepayments, only tax adjustments"*. That is a
whole **class** of adjustment the filing chain never touches, not a labelling omission — a strictly
better product thesis, found by reading rather than by reasoning.

**Method confirmation, 2-for-2: query the thread TITLE as a plain phrase plus a defect term.** Exactly
the shape run 23 prescribed. It worked on both attempts and is now the default for any known forum
thread under Mode B.

**Counter-evidence was found too, and is recorded on the row rather than buried:** a proposed
workaround (post a **fifth update after Q4**) that removes the need for any tool; a practitioner
holding that quarterly filing *"doesn't really create extra work"*; Xero's MTD IT return now live
for beta customers; TaxCalc's Summer 2026 release. **Whitespace stayed 3 because of these.**

### The salvage is the run's second-best outcome, and it came out of a kill

The construction-retentions vein was opened with the artefact-plus-failure shape and **killed on
defensibility within one query** — `Retention Track` is already on the Xero App Store doing exactly
the job. **But the vein contained a defect that belongs to an existing row.** Xero computes the CIS
deduction on the **gross** invoice rather than net of retention, with the reporter's own arithmetic
(*£250 invoice, 3% retention, CIS should be £48.50 on £242.50, Xero takes £50*) and a manual journal
per invoice as the only fix. A second board thread has **Xero Support telling customers to split
labour and materials onto separate invoices** to work around a CIS-suffered miscalculation. **ID 027
rose 12 → 13.**

**Generalisable lesson: a vein can be dead as a product and still be alive as evidence for a row you
already own. Do not abandon a killed vein before checking it against the backlog.** This is the first
time the project has done that, and it converted a wasted vein into the week's second result.

### Four kills, and the pattern across them is the finding

Retentions tracker (Retention Track on the Xero App Store; Payapps at **£199/£699 per month + VAT**;
free 14-column templates). UK leasehold service-charge accounts (four vendors; **not one line of real
buyer voice in the entire result set**). Xero Projects ↔ payroll labour cost (**Xero has shipped the
other direction** — project time into timesheets, AU first, UK/NZ following). Small-law-firm SRA
client-account reconciliation (five vendors plus free three-way Excel templates).

**NEW STANDING RULE, and it would have saved most of this run: before scoring, count how many of your
demand sources sell a competing product. If it is most of them, you have found a market, not a gap.**
In three of the four kills, *every* supporting source was a vendor selling the alternative
(`kenomont`, `getcheetah`, `jacrox`, `heyfield`, `livecosts`; `servicechargesorted`, `marklet`,
`levyboard`; `accountsforlawyers`, `writford`, `safeheld`, `matterly`, `adjurn`). **Vendor-marketing
density is a faster whitespace test than the defensibility query itself, because it is visible in the
result list before any second query is spent.**

**The defect-direct defensibility rule is now 6-for-6 and run 23's refinement was vindicated hard:**
pointed at five candidates, it killed four. **Still not one clean pass in six runs of use.**

**Statute-first is now 0-for-7** (SRA Rule 8.3 joins the list). The structure was textbook — five-week
cadence, COFA sign-off, no small-firm exemption — and it found zero practitioner voice, exactly like
the six before it. **Defect-first stays the only generator that works.**

### Channels and methods

- **NEW CHANNEL — `forums.aat.org.uk` WORKS, and it is the right buyer** (UK bookkeepers and
  accounting technicians). It supplied ID 037's fourth corroborating domain with real member text
  (*"Do you have separate excel files containing such information?"*). **Caveat that matters: a
  second, broader probe returned only STUDENT threads about the Spreadsheets exam, several from
  2008-2021.** The board has two populations and **the query must force the practising half — name a
  client-work artefact, never a skill or a tool.**
- **`community.dext.com` — DEAD.** The supplier-statement gap is closed by Dext's own shipped feature
  (its announcement calls it *"a heavily-requested feature for quite some time"*).
- **`community.servicem8.com` — WORKED OUT, drop it.** Run 23's surviving sliver closed in one query:
  Wink Reports already does line-item reporting with Xero integration; the request is ~5 years old.
- **THE BRIEF'S OWN GENERIC PHRASINGS WERE TESTED AND THEY FAIL.** `"I wish there was"` / `"is there
  a tool that"` on small-business manual work returned **ten results, every one a listicle or
  automation-vendor blog**, zero primary-source voice. **Fourth distinct method to fail under Mode B.
  Do not spend another query on them.** Salvage, context only: Xero's Dec 2026 survey of 1,000 US
  owners — **~11.9 hours a week in spreadsheets**, **77% track part of the business in
  spreadsheets** — vendor-sponsored and self-reported, so backdrop, never demand evidence.
- **Pricing anchors: the "competitor list prices" rename from run 23 is working.** Every anchor this
  run came from a published price page (Payapps £199/£699 + VAT). Flippa/Acquire was skipped for a
  fifth run and **should now be considered formally dropped**, as run 23 recommended.

### Housekeeping

- **ID 027 repositioned** in the active table to keep rough descending order after its rise to 13.
- **The run-24 priority lead is marked CLOSED** in the leads table so run 25 does not re-open it.
- **Active rows: 28** (no additions — the first run since run 17 to add none). **Ceiling: 15, held
  alone by ID 037.** Rows at 13: five (027, 029, 030, 025, 017). Rows at 12: one (006).
- **Deep-dive slot declined for the third time**, and this run **diagnosed it rather than repeating
  it** — see the dive-history entry for the arithmetic and the two candidate fixes.
- **Report length: 1,456 words** against ~1,400 (previous runs: 1,518 / 1,320 / 1,516), with roughly
  200 pipe-"words" in the four required tables. No evidence was cut to fit.

### Guidance for next week (run 25)

1. **STEP 0 first, always.** Six runs of ENOTFOUND; record the failure mode again.
2. **FIRST, SETTLE THE DIVE SLOT — do not simply decline it a fourth time.** Pick one: **(a) lower
   the floor to 11 and dive ID 032** (property-software tenant-ledger extraction — the ONLY
   never-dived row in a preferred category, in a backlog otherwise saturated with UK/AU accounting
   SaaS), or **(b) hold the floor at 12** and accept the slot fires only on a new 13+ row, which has
   happened twice in nine runs. **The recommendation is (a), on diversification grounds.** Record the
   decision either way so it is not re-litigated.
3. **Apply the vendor-marketing-density test BEFORE spending a defensibility query.** Count competing
   vendors in the first result list. Most of them selling the alternative = stop.
4. **Check every killed vein against the backlog before abandoning it.** This run's second-best result
   came from doing that once.
5. **ID 037's one remaining open question, now 0-for-2: Xero Workpapers / Silverfin-class coverage.**
   **Change the query shape** — go at Xero's **accountant** product pages (Xero Partner, Practice
   Manager, `xero.com/.../accountants-bookkeepers/`), NOT MTD software comparison sites, which is what
   both failed attempts returned. **Do not re-dive ID 037.**
6. **Work `forums.aat.org.uk` properly — it is the one live new channel.** Name a client-work artefact
   plus its failure; never a skill or a tool, or the student population swamps the result.
7. **Do NOT re-research:** construction retentions tracking, UK leasehold service-charge accounts,
   Xero Projects↔payroll labour cost, SRA client-account reconciliation, ServiceM8 exports of any
   kind, Dext supplier statements, generic `"I wish there was"` phrasings — plus everything on the
   weeks 2-23 lists. **Do not re-check** IDs 037, 027, 035, 036, 034, 031, 030, 029, 028, 033, or
   anything Stale or Retired. **`community.myob.com` stays at zero-to-one query; drop ServiceM8
   entirely.**
8. **ID 006 remains the standing retirement nomination**, carried forward untested for a FOURTH run.
   **Either test it next run or retire it unexamined and say so** — four runs of carrying it is now
   itself the problem.
9. **Escalation, twenty-fourth run.** Mode B supplied everything this run except the one thing it has
   never supplied: **a person saying they would pay.** That is precisely why ID 037 sits at
   Monetization 3 with a composite of 15 rather than 16. The ask is unchanged: **fetch access to
   Reddit (r/bookkeeping, r/Accounting, r/UKPersonalFinance) and Hacker News.** Six runs of identical
   DNS-level failure.
10. **The structural read at twenty-four runs, and this run supplies the fourth term.** Run 21: the
    scarce resource is **defensibility**. Run 22: defensibility dies in **the incumbent's own
    ecosystem**. Run 23: survive it by building what the incumbent **cannot build without admitting a
    defect**. **Run 24: the incumbent is usually already there, and you can see it in the result list
    before you spend a query — four of five veins died to a product that was one search away.** The
    question to ask at the START of a vein is no longer "is there a complaint?" but **"who is already
    selling into this, and is my evidence coming from them?"** ID 037 survives every one of these
    tests, which is why it is the only row that has ever reached 15 — and why the honest read on this
    project is now that **it has one real candidate and twenty-seven records of why the others
    failed.** That is a legitimate output, not a shortfall.

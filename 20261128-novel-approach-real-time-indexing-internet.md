# A New Approach to Real-Time Indexing of the Internet for AI Agents

*Brainstorm, 2026-11-28. Follow-on to `20261128-search-index-for-ai-agents.txt`.*
*Method: my own synthesis, plus two subagents. One researched the current (late-2026) state of non-crawl data primitives. The other generated 11 candidate architectures and red-teamed the strongest ones in proponent-vs-skeptic rounds. Facts that could not be verified are marked.*

---

## 0. TL;DR

**Stop indexing *pages*. Index *state changes*, and index *how to ask* for anything that can't be stored.**

Crawling fails for two separate reasons, and most proposals fix only one:

1. **Access.** A crawler is an uninvited stranger. It gets blocked by robots.txt, WAFs, anti-bot systems and paywalls.
2. **Representation.** HTML is a *rendering* of the data, not the data. The truth lives in backend JSON/GraphQL responses, databases, and events.

The proposed architecture, which I'll call a **Web State Exchange (WSX)**, solves both at once. It never sends an uninvited request. It acquires data only where it already flows legitimately:

| Tap | What it is | Why it's not crawling |
|---|---|---|
| **Origin taps** | Change-data-capture (CDC) from CDNs, hosting/CMS/commerce platforms, and publisher push feeds | The system of record emits the change itself |
| **Public firehoses & primary-source APIs** | Wikimedia EventStreams, AT Protocol, CT logs, EDGAR, Federal Register, GTFS-rt, package registries… | Data that is *designed* to be streamed |
| **Attested observations** | Network-layer responses from traffic that already happens: consenting humans' browsers and agents' own authorized fetches. Each is cryptographically attested and shared only if "anonymous-equivalent" | No extra request. It's a byproduct of real use |
| **Subscriptions** | Newsletters, alerts, status pages, announcement channels | The publisher's own consent mechanism |
| **Owner attestations** | Business owners and data holders pushing facts in response to visible, paid demand | Push, triggered by a price signal |
| **Licensed real-time feeds** *(added in §7)* | Exchange market data, official sports data, news wires, paid social firehoses | This is how Google itself gets most "live" data |
| **Permitted pull** *(added in §7)* | Identified, signed, conditional polling of machine-facing endpoints a publisher *offers* (RSS, News sitemaps, open APIs, paid-crawl endpoints) | Invited, not stealth. Closes the long-tail news gap |

Everything lands in an **append-only, signed ledger of claims**: *entity, attribute, value, valid-time, source, provenance tier, evidence*. Materialized views over it (entity graph, text and vector search, time series) answer agent queries as **evidence bundles**, not documents.

For data that can never be cached (personalized, per-query, logged-in), the index stores a **recipe**: a typed, learned description of the backend API. The agent executes that recipe itself, *in its own user's authorized context*. The index knows **where and how**; the agent does the **getting**.

Agents stop *searching* and start **subscribing**. A standing query ("tell me when Next.js ships a minor release" or "when the Milpitas council posts a new ADU ordinance") becomes a push subscription. Repeated search goes away entirely for monitoring-type needs.

---

## 1. First principles: what agents actually need

Google's index is optimized for a human scanning 10 blue links. Agents need something different:

| Human search need | Agent need |
|---|---|
| Ranked list of documents | **Claims** with values, units, timestamps |
| "Looks authoritative" (visual triage) | **Explicit provenance and trust tier** |
| Implicit freshness ("2 hours ago") | **Machine-checkable valid-time and staleness budget** |
| Prose | **Typed, structured data** (the JSON behind the page) |
| One-shot lookup | **Standing queries / subscriptions** and diffs |
| Free (ad-funded) | Per-call metering is *fine*, since agents can pay micro-amounts |
| Can't call APIs | **Can execute API calls** if told how |

That last row is the key unlock. **Agents are clients, not readers.** A human needs the page rendered. An agent can perform a typed API call directly, if something tells it which call to make. So an agent index doesn't have to *contain* everything. It has to contain everything **cacheable** plus a **map of how to get everything else**.

### The three classes of web data

Any piece of web data falls into one of three classes, and each needs a different strategy:

1. **Public-static / public-slow** (articles, docs, regulations, product specs, filings). These are cacheable. Store them as claims and documents, and refresh them on change signals.
2. **Public-dynamic** (prices, stock, schedules, wait times, scores, availability). These are cacheable *briefly*. Store them as time series with a learned volatility, keep them fresh through origin CDC and attested observations, and fall back to a recipe.
3. **Per-requester / private** (personalized search results, logged-in dashboards, quotes for *your* trip). **Never store these.** Store only the *recipe*, and let the user's agent execute it in the user's context.

Google treats everything like class 1. That is why it's great at articles and mediocre at "is this in stock at the store near me right now."

---

## 2. The Architecture (Web State Exchange)

```
                ┌─────────────────────────── AGENT INTERFACE ───────────────────────────┐
                │ query(q, freshness_budget, min_provenance, license_terms, budget)     │
                │ subscribe(standing_query) → push diffs                                │
                │ resolve(entity) → evidence bundle | recipe                            │
                └──────────────▲──────────────────────────────▲─────────────────────────┘
                               │                              │
   L5 VIEWS     entity/knowledge graph · text+vector · time-series · recipe index · topic streams
                               ▲
   L4 LEDGER    append-only signed CLAIMS  (crypto-shreddable, forks kept, supersession links)
                               ▲
   L3 NORMALIZE network payload → entity claims · API cartography · entity resolution · diffing
                               ▲
   L2 ACQUIRE   ① origin taps  ② firehoses/primary APIs  ③ attested observations
                ④ subscriptions  ⑤ owner attestations (demand market)
                               ▲
   L1 SIGNAL    change-signal mesh: "where did the world just change?" (metadata only)
                               ▲
   L0 ECON/GOV  demand ledger · license terms (RSL) · micropayments (x402) · contribution credit
```

### L1. Change-Signal Mesh: discovery without crawling

Google's real moat is discovery: learning that a new URL or fact exists. A crawler discovers by walking links. WSX discovers by **listening to infrastructure that already announces change**. None of these sources involves fetching third-party content:

- **New domains and services:** Certificate Transparency logs (now moving to the Static CT/"tiled" API, e.g. Let's Encrypt's Sunlight logs) and ICANN zone files (CZDS).
- **New or changed URLs:** IndexNow pings (Bing/Yandex/Naver/Seznam/Yep share them; *Google does not consume IndexNow*), WebSub hubs, RSS/Atom, and sitemap `lastmod`.
- **The web discovering itself socially:** every URL posted on the Bluesky/AT Protocol firehose, Fediverse relays, Wikipedia edits (EventStreams carries every edit on all public Wikimedia wikis), Hacker News and Reddit feeds. A new GitHub release, a city press release or a local news story usually gets *linked somewhere public* within minutes. The firehoses act as a distributed URL-discovery network that humans run for free.
- **Software:** GitHub events (note: GitHub cut retention to 30 days and slimmed payloads in 2025, and its own docs say "not built for real-time"), npm/PyPI change feeds, app-store version bumps, and container registries.
- **Institutions:** EDGAR, Federal Register public inspection, arXiv daily OAI-PMH, NWS alerts, and GTFS-rt.
- **Demand itself:** what agents are asking *right now* is the strongest signal of what should be fresh (see L0).

The mesh outputs a probabilistic **change map**: "entity/endpoint X probably changed at time T, confidence p." It schedules everything else. It never fetches content itself.

> Key reframe: Google spends enormous effort *predicting* when pages change and re-crawling them on a schedule. WSX inverts this. It waits to be *told*, and spends acquisition effort only where a signal or a demand appears.

### L2. Acquisition taps

#### ① Origin taps: the system of record emits changes (highest trust)

- **CDN-layer CDC.** Cloudflare, Fastly, Akamai, CloudFront, Vercel and Netlify see every origin response, *including JSON API responses*. A publisher-controlled opt-in ("publish my public change feed") makes the edge emit a canonicalized payload plus a diff whenever a cacheable public response's content hash changes. Cache purges are already change events. This is the only path with **write-time freshness and zero publisher engineering**. Precedent: Cloudflare already ships pay per crawl (HTTP 402), an AI Index beta (per-domain index the owner controls, plus an "Open Index"), and one-click NLWeb. The direction exists. The open question is whether the output becomes a *neutral feed* or a *toll booth*.
- **Platform CDC.** The long tail is long at the *site* level but short at the *infrastructure* level. Shopify, WordPress.com/Jetpack, Wix, Squarespace, Substack, Ghost, Webflow, Eventbrite, Calendly, Toast/OpenTable-style booking systems, and GitHub Pages together host a huge share of small-business and creator sites. Each one can emit database-level change events for *public objects* (product, variant, stock, price, post, event, capacity, hours). It's structured ground truth *before* rendering. Roughly 30 bilateral deals would cover a disproportionate share of the long tail.
- **Publisher-native endpoints.** MCP servers, NLWeb (every instance is also an MCP server; early partners included Shopify, Tripadvisor and Eventbrite), A2A agent cards (`/.well-known/agent-card.json`), and Schema.org/JSON-LD (about 43–50% of home pages carry some structured data). WSX treats these as *pull-on-signal* sources: when the mesh says something changed, query the publisher's own endpoint. That isn't crawling, because the publisher built the endpoint *for* agents.
- **Licensed feeds.** These are the existing AI-licensing deals (Reddit, NYT, AP, etc.) re-expressed as feeds into the ledger, carrying their license terms per record.

**Origin signing.** Each origin-tap record is signed by the origin, or by its CDN on the origin's behalf. This is the mirror image of **Web Bot Auth** (now an IETF working-group draft: bots sign *requests* with HTTP Message Signatures). WSX proposes the inverse, **"Web Content Auth"**: origins sign *responses*, so any cache can redistribute them with proof of origin. Signed HTTP Exchanges (SXG) are a historical precedent for this idea. *[I haven't verified their current support status.]*

#### ② Public firehoses & primary-source APIs (high trust, narrow)

Ingest directly from the source of truth instead of from news *about* it: EDGAR (10 req/s), Federal Register API, FRED v2 (bulk release data), openFDA, Socrata municipal portals (SODA3, app token), GTFS-realtime (the Mobility Database lists 6,000+ feeds), NWS alerts (CAP/GeoJSON), arXiv OAI-PMH, package registries, and Wikimedia.

Lesson from the research: **these primitives are fragile**. In 2025–26, Crossref Event Data was shut down (April 2026), GitHub slimmed its events, npm deprecated replication endpoints, and data.gov's catalog shrank. WSX must treat every source as mortal. It needs to store history, detect when a source stops changing (death or format drift), and keep fallbacks.

#### ③ Attested observations: the bootstrap engine (medium trust, broad)

This is the genuinely new part. It covers everything publishers haven't opted into, and it does so **without making any request that wouldn't have happened anyway**.

**3a. Agent-Exhaust Commons.** Agents already fetch the same pages thousands of times a day. Each agent connected to WSX (e.g., through an MCP server or SDK) checks the commons first. It fetches only on a miss or a stale entry, and then **contributes the result back**. Supply grows with demand, so there's no cold start for whatever agents actually care about. It *reduces* origin load by orders of magnitude, which makes it the first AI-access proposal that is a net gift to publishers.

**3b. Witness Network.** Consenting humans run a browser extension or an agent-browser default (cf. Brave's opt-in Web Discovery Project, which already contributes visited URLs and metadata to Brave Search's index). It records the **network layer** (fetch/XHR/GraphQL/WebSocket payloads), the post-render DOM and the accessibility tree. It does not record pixels. A local scrubber runs before upload.

Both sub-taps run under three hard rules:

1. **Anonymous-equivalence gate.** A response is shareable only if it's what *any logged-out visitor* would get. The client checks this with a cookieless/credential-less re-request (made by the *user's own client*, at human scale) plus a structural diff. Anything session-dependent is **never shared**. Only its *shape* (schema, endpoint, parameters) feeds the recipe index. This puts the commons in the posture of the Wayback Machine or Common Crawl ("what any visitor sees"), not of redistributing someone's account.
2. **Cryptographic attestation.** Each contribution carries a **zkTLS / TLSNotary / DECO-style proof** that the bytes really came from the origin's TLS certificate at time T. This stops a contributor from fabricating a competitor's price. (It does *not* stop the origin itself from cloaking. See §5.)
3. **Preference snapshot.** Each record carries the origin's robots/AI-preference/RSL state at capture time. A later opt-out is honored retroactively through crypto-shredding (L4).

#### ④ Subscriptions: content publishers *want* pushed

Dedicated inboxes and listeners subscribe to newsletters, press lists, government bulletins, restock and recall alerts, status pages (Statuspage/Atom), public Discord/Telegram/Slack announcement channels, YouTube WebSub, and app release notes. This is event-shaped content (launches, recalls, schedule changes), often *before* the website updates. Subscription is the publisher's own consent mechanism. Transactional and personal mail is never touched.

#### ⑤ Owner attestations via a demand market

Publish an aggregated, privacy-thresholded demand signal: *"4,000 agents asked about Sunday pharmacy hours in Lisbon this hour; 62% of answers were stale."* Business owners, data holders and witnesses can then fill it: a shop owner pushes their hours for a few cents, or a city clerk pushes the new ordinance. **It pays only for provenance-graded fills**: an origin-signed record, a verified-owner claim, or a quorum of independent attested witnesses. The market is a *recruitment* mechanism, not a truth mechanism. It also brings in **offline truth** that no website has.

### L3. Normalization: from network payloads to claims

- **API Cartography.** Observed traffic (from ③ and from the agents' own executions) is used to infer each site's backend contract: endpoints, parameters, pagination, entity-ID relationships, and GraphQL query shapes. The output is a typed **virtual API per site**: `GET /api/v2/listing/{id} → {price: Money, available_until: DateTime}`. Inference is passive. Execution is never done at scale by the index itself, because that would just be crawling with better aim.
- **Payload → claims.** A JSON response becomes claims: `(entity: listing:abc, attr: price, value: 1299 USD, observed_at, valid_from, source, tier, evidence_hash)`. Claims are mapped to Schema.org where possible and to a learned ontology elsewhere.
- **Entity resolution.** "Joe's Thai, 123 Main St" on Yelp, Google Business, Toast and the restaurant's own site all resolve to one entity node. That way claims accumulate and conflicts become visible.
- **Diffing and volatility learning.** Every attribute gets a learned change rate (prices: hours; hours of operation: months; regulations: on event). That rate drives TTLs and refresh priority.

### L4. The Ledger: append-only, signed, forgiving

Modeled on Certificate Transparency, but for content claims:

- **Every claim is a signed record** carrying: observer class, source, request shape, payload hash, canonical value, valid-time, transaction-time, and evidence (origin signature, zkTLS proof, quorum set).
- **Bitemporal.** "What was true at time T" and "what did we believe at time T" are both queryable. This answers the earlier conversation's need for audit-proof citations.
- **Supersession links.** Each claim links to the claim that `amends`, `repeals`, or `supersedes` it. For regulations and code versions this is first-class.
- **Forks, not overwrites.** When witnesses disagree with the publisher, both are kept. The query layer decides how to present the disagreement.
- **Crypto-shredding for erasure.** Payloads are encrypted with per-record (or per-origin) keys. GDPR erasure, or a publisher opt-out, destroys the key. The append-only *hash chain* survives while the *content* becomes unrecoverable. This resolves the "append-only vs. right-to-be-forgotten" conflict the red-team flagged.

### L5. Views and the agent interface

Materialized views over the ledger: an entity/knowledge graph, hybrid lexical and vector search (lexical matters for exact version strings and error codes, which is where semantic search blurs), time-series stores, topic streams, and the **recipe index**.

**The agent API has three verbs:**

```
query(
  q,                         # natural language or structured
  freshness_budget="15m",    # max acceptable staleness
  min_provenance="attested", # origin_signed | attested_quorum | attested | observed | unverified
  jurisdiction/time filters, # hard metadata filters BEFORE semantic retrieval
  license_accept=[...], max_spend=0.002
) → EvidenceBundle

subscribe(standing_query, delivery=webhook|stream) → push diffs

resolve(entity_or_need) → EvidenceBundle | Recipe
```

**An EvidenceBundle looks like this:**

```json
{
  "answer_claims": [
    {"entity": "shop:joes-thai-milpitas", "attr": "open_now", "value": true,
     "valid_from": "2026-11-28T11:00-08:00", "observed_at": "2026-11-28T13:41:07-08:00",
     "tier": "origin_signed", "source": "toast-platform-cdc",
     "evidence": {"sig": "...", "license": "rsl:ai-input;attribution"}}
  ],
  "disagreements": [
    {"attr": "closes_at", "values": {"21:00": ["origin_signed"], "22:00": ["3 witnesses, 2026-10-02"]},
     "note": "witness claims predate origin update"}
  ],
  "staleness": "ok",
  "recipe": null,
  "cost": 0.0004
}
```

When the cached answer is too stale, or the data is class 3 (per-requester), the bundle contains a **Recipe** instead:

```json
{
  "recipe": {
    "kind": "http", "method": "GET",
    "url_template": "https://example-air.com/api/fares?from={from}&to={to}&date={date}",
    "auth": "user_session_required",
    "response_schema": {"fares": [{"price": "Money", "cabin": "enum"}]},
    "execute_in": "user_context",
    "share_back_if": "anonymous_equivalent",
    "observed_reliability": 0.97, "last_schema_change": "2026-11-20"
  }
}
```

The agent runs the recipe through the user's browser, session or authorized client. That is the same thing the user would do by hand, just faster. If the result passes the anonymous-equivalence gate, it flows back into tier ③. This is the **structural answer to server-side, API-only content**: never scrape the render, and call the backend the way the site's own frontend does, as a legitimate client.

**Subscriptions are the quiet revolution.** A large share of real agent "searches" are really monitoring: "has X changed?", "what's new in Y?", "tell me when Z." In WSX these are standing queries over the ledger's change stream. They cost nothing per poll, and each change arrives seconds after it lands in the ledger. This is also exactly how a curated vertical index (e.g., regulatory changes by jurisdiction, from the earlier conversation) would be delivered.

### L0. Economics and governance: why anyone participates

The biggest lesson from the research is that **supply doesn't appear without visible demand**. llms.txt has measurable adoption (roughly 6–28% of domains depending on the study), yet Ahrefs found **97% of llms.txt files received zero requests**, and no major AI provider has confirmed reading them. Publishers built it and nobody came. WSX inverts that:

- **Demand ledger.** Each publisher can see, in a dashboard: "Your data was requested 80,412 times by agents this week; 71% served from the commons, 29% stale; $X is waiting if you connect your origin feed." That number is what converts publishers from blockers into suppliers.
- **License terms travel with the record.** RSL 1.0 (Dec 2025; backed by Reddit, Yahoo, Medium, Quora) already defines `ai-index`, `ai-input` and `ai-all`, plus pay-per-crawl and pay-per-inference terms. The query interface filters on the license terms an agent accepts.
- **Micropayments.** x402 (HTTP 402 for agents; Cloudflare/Coinbase, later Linux Foundation stewardship per reports) and similar rails pay origins per *retrieval/use*, not per *crawl*. This is better for publishers than pay-per-crawl, which only catches bots that identify themselves.
- **Contribution credit.** Agents that contribute attested fresh fetches earn read credit, on the BitTorrent ratio model. This counters free-riding on the commons.
- **Neutral governance.** WSX must be a neutral protocol plus a ledger, with multiple operators (like CT logs or DNS roots), not one company. Otherwise every platform signs an exclusive with one AI lab (the Reddit–Google template), and we end up with five walled indices.

---

## 3. Provenance tiers (how agents decide what to trust)

| Tier | Source | Trust | Freshness | Coverage |
|---|---|---|---|---|
| **T1 origin_signed** | CDN/platform CDC, publisher endpoints, licensed feeds, primary-source APIs | Highest (origin's own word) | Seconds | Grows with economics |
| **T2 attested_quorum** | ≥k independent zkTLS-attested observations from diverse networks/geos | High | Minutes | Head + torso |
| **T3 attested** | Single zkTLS-attested observation | Medium | Varies | Broad |
| **T4 owner_claim** | Verified-owner push via the demand market | Medium-high for owner facts | On demand | Offline truth |
| **T5 observed** | Unattested witness/subscription content | Low-medium | Varies | Long tail |
| **T6 recipe** | No stored value; "here's how to ask" | N/A (live) | Live | Anything reachable by the user |

Agents declare `min_provenance` per task. A medical-billing agent demands T1. A shopping agent accepts T2. A curiosity query accepts T5.

---

## 4. Worked examples

**"Latest release of library Y, and what changed?"**
The mesh sees the GitHub release event or the PyPI/npm feed bump within seconds, *and* the release URL posted on Bluesky and HN. The release notes and changelog are ingested as T1 claims (`package:Y version 4.2.0 released_at …`, plus parsed breaking changes). The coding agent had `subscribe("releases of Y")`, so it gets pushed a diff. No search happens. This fixes the "lazy trigger" problem from the earlier conversation: the agent doesn't have to *decide* to search, because the fact arrives.

**"Is the Thai restaurant down the street open right now?"**
The restaurant's ordering platform emits hours and online-ordering status as T1. Without a platform deal: witnesses who viewed its ordering page today contributed attested JSON from its menu/status API (T2/T3). If both are stale: the demand market shows the owner a prompt ("200 people asked this week"), and the agent gets a recipe to check the live status endpoint itself.

**"New ADU ordinance in Milpitas?"**
The city's agenda system (Legistar/Granicus-type platform CDC, or the city's RSS or email bulletin, ④) emits the agenda item. Normalization tags it `jurisdiction=CA/Santa Clara/Milpitas, topic=zoning.adu, status=proposed`. When it's adopted, a supersession link marks the old rule `amended_by`. The vertical "regulatory index" product from the earlier conversation is simply a curated view plus a subscription over this ledger.

**"Cheapest flight SFO→NRT on Dec 20?"**
Class 3: per-query, per-requester, constantly changing. WSX returns T2 recent anonymous-equivalent fare observations as a *prior* ("typically $X–Y, observed 14 min ago"), plus recipes for the airlines' and OTAs' fare APIs. The agent executes them in the user's context. Results that pass the gate flow back and make the next agent's prior better.

---

## 5. Red team: the hardest objections and the best current answers

The brainstorm subagent ran proponent-vs-skeptic rounds on the strongest components. Condensed:

**"The witness network is just a distributed scraper with a privacy policy."**
→ It is only defensible under the anonymous-equivalence gate: share only what any logged-out visitor sees, which is the posture of Wayback and Common Crawl. Relevant law: *hiQ v. LinkedIn* (9th Cir. 2022: scraping public data is likely not "without authorization" under the CFAA, though hiQ later lost on contract) and *Meta v. Bright Data* (2024: logged-out scraping of public data didn't breach Meta's terms). But *Reddit v. SerpApi/Perplexity* (S.D.N.Y., July 2026) let DMCA **anti-circumvention** claims proceed. So **anything that bypasses an anti-bot measure is radioactive**. WSX must never circumvent; it can only observe real sessions. Counterpoint: the gate destroys a lot of the value, because much server-side data is session-bound. That's why the recipe tier exists.

**"Publishers will cloak: serve witnesses or agents a different truth."**
→ Cloaking against a population of *real humans* is self-defeating, because those are the publisher's actual customers. Quorum across diverse networks catches it on the head and torso. **Weakness:** on the long tail there's one witness per page per month, so quorum is a fantasy exactly where coverage is needed. A partial answer: platform CDC covers much of the long tail with T1 instead.

**"zkTLS proves the bytes came from the server, not that the server told everyone the same thing."**
→ Correct, and unsolved. A/B tests, geo-pricing and personalization make "truth" plural. The index needs a model of **legitimate variance** (geo, A/B, time) versus **manipulation**, and nobody has one yet.

**"Sybil contributors will poison the commons."**
→ Attestation makes *fabrication* impossible. Sybils can still *select* which true responses to submit (e.g., only cherry-picked geo variants). Mitigations: contributor reputation, network and geo diversity requirements for quorum, and weighting by attestation provenance.

**"The CDNs and platforms will build toll booths, not a neutral feed."**
→ That's likely by default (Cloudflare pay per crawl is literally a toll booth). The counter-pitch: a *publisher-owned* change feed into a neutral ledger, with the CDN as a paid pipe, monetizes better than per-request tolls that only catch self-identifying bots. Whether that's persuasive is a business question, not a technical one.

**"Append-only ledger vs. GDPR erasure / publisher takedown."**
→ Crypto-shredding (§L4). Content becomes unrecoverable, and the integrity chain survives.

**"Demand signals leak intent."**
→ Aggregate with k-anonymity thresholds and differential privacy. Publish demand only at coarse granularity (topic × region × hour).

**What I'd explicitly *drop*** (red-team consensus): mobile-app traffic observation (certificate pinning, Play Integrity/App Attest, explicit ToS bans; emulator farms *are* bots) and OS-level accessibility capture (the largest privacy blast radius, and "is this screen public?" has catastrophic false positives). App-only data should come through T1 platform deals instead.

---

## 6. How this compares

| | Google | Exa / Tavily / Firecrawl | **WSX** |
|---|---|---|---|
| Acquisition | Crawl (VIP robots access) | Crawl + livecrawl | Origin CDC, firehoses, attested observations, subscriptions, owner push. **No crawl** |
| Unit indexed | Page | Page/chunk + embedding | **Claim** (entity-attr-value-time-provenance) + **recipe** |
| Server-side/API data | Only if rendered into HTML | Only if rendered | **Native**: network-layer payloads and recipes |
| Freshness model | Predict and re-crawl | Cache + on-demand fetch | **Told** (push/CDC) + demand-driven |
| Discovery | Link graph + sitemaps + pings | Own crawl | Change-signal mesh (CT, zones, firehoses, IndexNow, demand) |
| Trust signal | PageRank/authority | Semantic relevance | **Explicit provenance tier + evidence** |
| Per-user data | No | No | **Recipe executed in the user's context** |
| Monitoring | Alerts (weak) | Monitors (polling) | **First-class subscriptions over a change stream** |
| Publisher relationship | Traffic-for-access bargain (eroding) | Adversarial-ish | **Paid supplier + load reduction** |

---

## 7. Stress test: can this actually be *as real-time as Google*?

*Added after review. Sections 1–6 optimized for "no crawling." This section measures the design against the bar that actually matters: **to replace Google for agents, it must be at least as good as Google at getting the latest information.***

### 7.1 Google's "real-time" is mostly not crawled

The most important fact for this question: **Google's live answers for scores, stock quotes, weather and much of breaking news do not come from crawling.** They come from **licensed structured feeds** shown in dedicated answer boxes (OneBoxes):

- **Sports scores:** official and commercial sports-data providers (the Sportradar / Stats Perform / Genius Sports tier) and league deals. *[Exact Google vendors not verified.]*
- **Stock quotes:** exchange market data through data vendors. Google Finance's own disclaimer lists per-exchange delays; many non-US quotes are delayed by about 15–20 minutes. Google is **not** a real-time trading-grade source.
- **Weather:** historically licensed provider data, now mixed with Google's own forecasting models and government sources (NWS/NOAA etc.). *[Current vendor mix not verified.]*
- **Breaking news:** a dedicated news crawl running at very high frequency on known publishers, plus News sitemaps, plus publisher relationships. This is where crawling genuinely matters.
- **Social media:** Google has *limited* real-time access. X/Twitter, Instagram, Facebook and TikTok are largely walled, and logged-in content isn't indexed. Reddit is the notable licensed exception (the reported ~$60M/yr deal, now reportedly in renegotiation).

So "as good as Google at real-time" splits into two very different claims:

1. **Structured live verticals** (scores, markets, weather, flights, traffic). Google wins here through **licensing and push feeds, not crawling**. WSX can match it on exactly the same terms. In fact the feeds slot straight into the WSX design as origin-signed claims.
2. **Unstructured fresh web** (a news article published 4 minutes ago, a new blog post, a local outlet's story, a forum thread). Google wins here through **crawl scheduling + VIP robots access + 25 years of publisher pings**. *This is where the original "no crawling" design is genuinely weaker,* and the gap has to be closed explicitly (§7.4).

### 7.2 Category-by-category verdict

Latency = time from the event happening in the world to an agent being able to retrieve it.

| Category | How Google gets it | Google latency (approx.) | How WSX gets it | WSX latency (target) | Verdict |
|---|---|---|---|---|---|
| **Live sports scores** | Licensed data feeds | Seconds–tens of seconds | Same licensed feeds (T1), plus league/broadcaster public JSON via recipes and witness observations | Seconds | **Par** with licensing. Without a license: witness/recipe data from popular score apps is near-par for major games and weak for minor leagues |
| **Stock prices** | Vendor feeds, often delayed per exchange | Real-time to 20 min | Licensed consolidated feeds (US SIP via vendors; free/cheap real-time from some venues, e.g. IEX/crypto exchanges' open WebSockets) | Sub-second to seconds | **Can beat Google** (Google isn't trading-grade), but only by paying exchange licensing. Free data is delayed |
| **Company events (filings, press releases)** | Crawl EDGAR/newswires/IR pages | Minutes | EDGAR real-time feed, newswire feeds (Business Wire / PR Newswire / GlobeNewswire, licensed or email-subscribed), IR page CDC, earnings-call webcast transcripts | Seconds–1 min | **Better.** Primary source, structured, pushed |
| **Weather & alerts** | Licensed provider + own models | Minutes | NWS API/CAP alerts, NOAA model output and radar (MRMS), METAR, ECMWF/DWD/JMA open data, personal weather station networks | Seconds (alerts) to minutes (obs) | **Par to better.** Government weather data is the original source and is open in most of the world |
| **Global breaking news** | High-frequency news crawl + sitemaps | ~1–15 min after publish | Wire feeds (AP/Reuters/AFP, licensed), publisher RSS/WebSub/News sitemaps (permitted pull), GDELT (15-min cadence, free), social firehose event detection | Seconds–minutes. *Event detection* can **precede** articles | **Par to better** if wires are licensed. The social firehose often shows the event before any article exists |
| **Local news** | News crawl of local outlets (many block AI bots but allow Googlebot) | Minutes–hours | Local outlets' RSS / email bulletins / social accounts, local gov alerts, 511 traffic and transit feeds, public safety feeds where public, Waze-for-Cities-style data-sharing programs, witness observations | Minutes | **Mixed.** Better for structured local events (alerts, closures, transit). **Worse** for local *articles* unless outlets push or permit pull |
| **Social media: Bluesky/Fediverse** | Partial crawl | Minutes–never | Native firehose (AT Protocol relay / Jetstream, ActivityPub relays) | **Sub-second** | **Much better** |
| **Social media: Reddit** | Licensed (reported deal) | Minutes | Paid Reddit Data API / license | Seconds–minutes | **Par**, but only with a license |
| **Social media: X, Instagram, Facebook, TikTok, Threads** | Mostly limited / not indexed live | Poor | Paid X API tiers (expensive), Threads' partial ActivityPub federation, YouTube WebSub, platform research APIs (limited eligibility), witness observations of *public* posts | Varies | **Par (both weak).** No one gets these without a platform deal. *Neither Google nor WSX "has" X in real time unless they pay* |
| **Software releases** | Crawl GitHub/registries | Minutes–hours (often stale in practice) | GitHub events, registry feeds, release WebSub/Atom, social link discovery | Seconds–minutes | **Better** |
| **Prices / stock / availability (commerce)** | Merchant Center feeds + crawl | Hours–days for crawl; faster via Merchant feeds | Platform CDC (Shopify etc.), witness JSON, recipes executed live | Seconds (CDC) / live (recipe) | **Better.** Google mostly sees the render, not the API |
| **Brand-new page on a random unaffiliated site** | Discovered via links/sitemaps, crawled | Minutes (big sites) to days (small) | Discovery via social links, CT logs, IndexNow, sitemaps. Content via permitted pull, witness, or recipe | Minutes if linked/pinged. **Possibly never** if not | **Worse.** This is the residual gap |

**Bottom line:** For most of what people mean by "live" (scores, markets, weather, filings, social, breaking events), **Google isn't crawling either**. A feed-and-push architecture can match or beat it. Its "live" advantage there is *licensing budget*, which is money, not technical magic. The real, structural gap is the **long tail of fresh unstructured pages from sites that are not on a big platform, don't ping, don't post on social, and block non-Google bots.**

### 7.3 Real-time has to be engineered end-to-end, not just sourced

Getting data from push feeds doesn't make the *index* real-time. Exa's weakness (from the earlier conversation) was **ingestion lag**: neural embedding is slow, so new pages sit in a queue. WSX must make the *pipeline* real-time:

- **Hot path / cold path split.** Streaming sources go through a hot path: parse → claim → ledger → subscriber fan-out, with a target of **< 1–2 s p95**. That path uses **only cheap operations**: schema mapping, entity ID lookup, lexical indexing. Embedding, entity resolution refinement, summarization and cross-source reconciliation happen on the cold path, *after* the claim is already queryable.
- **Queryable before understood.** A new claim is served immediately at `tier=T1 / confidence=unreconciled`. The agent can see it, with a flag. Google does the same thing: it shows fresh results before ranking signals mature.
- **Live-state stores, not documents.** Scores, prices and weather obs live in key-value "current state" tables keyed by entity (`game:nba:2026-11-28:GSW-LAL → {score, clock, period}`), updated in place and mirrored to the ledger. A query for "current score" is a key lookup, not a search.
- **Event detection on firehoses.** Cluster bursts across social firehoses, wire headlines, CT/DNS anomalies, status pages and alerts to emit **event entities** ("earthquake M5.8 near X", "outage at Y", "trade: player Z") *before* articles exist. Each one gets a confidence score that rises as corroborating sources arrive. This is how WSX gets *ahead* of Google on breaking news rather than behind it.
- **Push to agents.** Subscribers get WebSocket/SSE/webhook diffs. An agent watching a game, a ticker or a storm never re-queries.
- **Freshness SLOs per category**, measured continuously against ground truth (e.g., the official league feed, the exchange's own timestamp). Publish the dashboard. "As good as Google" should be a measured claim, not a vibe.

### 7.4 Closing the long-tail fresh-web gap honestly

The original design leaned too hard on "never fetch." The goal behind it was to avoid *stealth, unwanted, blockable crawling*. It was never to refuse every request. Distinguishing **invited** from **uninvited** fetching recovers most of the gap without breaking the principle:

1. **Permitted pull (new tap ⑥).** Identified (Web Bot Auth–signed), polite, conditional (`If-None-Match`/`If-Modified-Since`) polling **only of machine-facing endpoints a publisher deliberately offers**: RSS/Atom, Google-News-style news sitemaps, `sitemap.xml` with `lastmod`, open JSON APIs, NLWeb/MCP endpoints, and pay-per-crawl endpoints (HTTP 402) where WSX *pays*. Polling a feed a publisher publishes *for* machines is the intended use, not crawling in the problematic sense. Most of the world's news outlets still publish RSS. Combined with ETags, polling every 30–60 s for active news sources is cheap for the origin.
2. **Respect but reward.** Where a site allows Googlebot but blocks unknown bots, offer the deal Googlebot implicitly offers (value back to the site) explicitly: the demand dashboard, licensing revenue through RSL/x402, and attribution links in agent answers. The pitch is "allow WSX-Agent, signed and paid," rather than "let us crawl."
3. **Social-link discovery as a crawl substitute.** Long-tail news nearly always gets *linked* somewhere public within minutes (Bluesky, Fediverse, Reddit, HN, Wikipedia references, newsletters). The link plus its surrounding post is an immediate low-tier signal ("new article at URL X, titled Y, about Z"). Content then arrives through permitted pull, witness observation, or the agent's own recipe execution.
4. **Agent-triggered live fetch as the final fallback.** When an agent needs something fresher than the index has, and the source isn't push or permitted-pull, the agent fetches it **itself, in its user's context** (same as the recipe model), and the anonymous-equivalent result flows back into the commons. This is the honest equivalent of "the user opens Google and clicks result #7." It's a user-initiated retrieval, not a crawl, and it is *at least* as fresh as Google because it's live.
5. **Witness coverage of the head.** For the most-visited fresh pages (major news, viral posts), consenting human visitors' attested observations arrive within minutes of publication, because humans get there first.

After these additions, the remaining gap is narrow and well-defined. It's **brand-new pages on small, unaffiliated, non-pinging, non-linked sites that nobody, human or agent, has visited yet.** Google also struggles here, often taking hours to days to discover such pages. For agents, the practical cost is small, because a page nobody links to, visits or pings is rarely the answer to a real-time question.

### 7.5 The uncomfortable trade-offs

- **Real-time costs money, for everyone.** Matching Google on scores, markets, wires and big social platforms requires the **same licenses Google pays for**. A WSX operator (or consortium) needs a licensing budget comparable to a major search engine's data budget. The approach is technically sound; the barrier is commercial.
- **Walled social is a shared blind spot.** X, Meta and TikTok in real time are available only by paying the platform. No architecture fixes this, and Google doesn't either. Be clear with agents about it: return `coverage: excluded(platform=X)` rather than silently answering from partial data.
- **"No crawling" was softened to "no *uninvited* crawling."** Pure push/observation cannot match Google on the unpinged long tail. Invited pull (feeds, sitemaps, paid crawl endpoints) is necessary, and it's consistent with the spirit of the original constraint: don't be the bot that gets blocked.
- **Freshness ≠ correctness at the moment of breaking news.** The fastest signals (social bursts) are the least reliable. WSX's advantage is that it *says so*: an event entity at `confidence 0.4, 3 unverified sources, 90 seconds old` is more useful to an agent than Google's choice between showing nothing and showing a speculative headline.

### 7.6 Revised verdict

| Dimension | vs. Google |
|---|---|
| Structured live data (scores, weather, filings, transit, commerce state) | **Par or better**, given licenses |
| Markets | **Better** with exchange licenses; worse without |
| Breaking-event detection | **Better** (firehose event detection precedes articles) |
| Open social (Bluesky/Fediverse) | **Much better** |
| Walled social (X/Meta/TikTok) | **Par**: both need deals |
| Major news articles | **Par** via wires + RSS/WebSub/news sitemaps + witnesses |
| Local news articles | **Slightly worse** until outlets push or permit pull |
| Per-user live data (fares, availability, personalized results) | **Much better**: Google can't execute in the user's context |
| Monitoring / "tell me when" | **Much better**: native subscriptions |
| Unpinged, unlinked, unvisited long-tail pages | **Worse**, a narrow but real gap |

So the approach *can* be as good as Google for real-time information in the categories agents mostly need, and better in several. That only holds if it (a) licenses the same live feeds Google licenses, (b) engineers a sub-second hot path, and (c) accepts invited pull alongside push. The Phase 1 vertical from §8 should be chosen with this in mind: **software releases, weather/alerts, SEC filings or open social** are categories where WSX can **demonstrably beat Google on freshness from day one without licensing costs**. That makes them the ideal proof points.

---

## 8. Phased path: how this could actually get built

The full system is a decade-scale, consortium-scale project. The path matters more than the end state:

1. **Phase 1: open firehoses + primary sources + subscriptions, in one vertical.** No permission needed. Build the ledger, claim model, provenance tiers, supersession and subscriptions. Pick a vertical from the earlier list where primary sources are rich and staleness is costly: municipal/regulatory, software releases, or public-sector procurement. Ship it as an MCP server. *This alone beats web search for its vertical.*
2. **Phase 2: the Agent-Exhaust Commons.** Agents using the MCP server contribute their (anonymous-equivalent, attested) fetches back. The recipe index starts learning from them. Coverage grows with usage, and the demand ledger starts accumulating numbers.
3. **Phase 3: the demand dashboard for publishers.** Show the demand numbers to publishers and local owners and open the push channel (owner attestations, publisher endpoints, RSL terms, micropayments).
4. **Phase 4: platform and CDN CDC deals**, using the demand data as leverage. This is where long-tail coverage becomes T1.
5. **Phase 5: the witness network** via a partnership with an agent-browser or privacy browser (the Brave Web Discovery Project is the existence proof), once the gate and scrubbing are battle-tested on agent exhaust.
6. **Throughout: neutral governance.** Multiple ledger operators, an open claim schema, and an open recipe format, so it becomes infrastructure rather than another walled index.

The first two phases need no one's cooperation and no crawling. That makes the idea testable *now*, at small scale.

---

## 9. The hardest unsolved problems (where the real invention is)

1. **Response-level public/private classification.** Can an automated system decide, for an arbitrary JSON response, "anyone would get this" versus "this leaks the user"? The cookieless diff is only a heuristic, and one false negative is a privacy incident. *Whoever solves this owns the observation tier.*
2. **Legitimate variance vs. manipulation.** Truth is plural (geo, A/B, time, personalization). We need a formal model of what variance is expected per attribute per site, so cloaking and poisoning stand out. Quorum doesn't work where it's most needed (the long tail).
3. **The legal status of "observed, then shared."** Every non-origin tier rests on the unsettled theory that redistributing an attested, anonymous-equivalent observation is caching, not infringement or ToS breach. *Reddit v. SerpApi* shows anti-circumvention is the live wire. This is why the economics (L0) aren't optional: they turn potential litigants into paid suppliers.
4. **Recipe stability.** Undocumented backend APIs drift weekly. Recipes need continuous re-learning, version detection and graceful degradation, essentially self-healing API clients at web scale.
5. **Neutrality.** Every strong participant (CDNs, platforms, AI labs) is incentivized to make this exclusive. The technical design is easier than keeping it open.
6. **Primary-source mortality.** Public feeds died or shrank in 2025–26 (Crossref Event Data, GitHub events, npm replication, data.gov entries). The index must outlive its sources by archiving history and detecting drift and death.

---

## 10. One-paragraph summary

The web already announces most of its own changes, through certificate logs, zone files, IndexNow, WebSub, social firehoses, institutional APIs, platform databases, CDN edges, newsletters, and billions of legitimate human and agent sessions. Crawling ignores all of that and re-derives change by repeatedly knocking on doors, increasingly uninvited. A **Web State Exchange** listens instead. It records changes as **signed, bitemporal claims** with explicit provenance. It captures the **network layer** (the JSON behind the page) rather than the paint. For anything that can't be stored, it hands the agent a **recipe** to call the backend itself as the user's legitimate client. It replaces repeated search with **subscriptions**, and it turns blocking publishers into paid suppliers by making agent demand **visible and payable**. The approach is new in what it treats as the unit of the index (claims and recipes, not pages), in how it learns about change (by being told, not by polling), and in how it gets access (riding traffic that already happens, not sending more).

---

### Appendix A: Verified primitive status (late 2026, from the research pass)

- **IndexNow:** Bing, Yandex, Naver, Seznam, Yep. **Not Google.**
- **WebSub:** W3C Recommendation; still used for YouTube push.
- **Google Indexing API:** JobPosting/BroadcastEvent only; 200/day default.
- **AT Protocol relay:** Sync v1.1 (May 2025). Jetstream is a simpler JSON version but carries no sync proofs.
- **Wikimedia EventStreams:** SSE covering all public wikis; resumable.
- **GitHub Events:** 30-day retention and slimmed payloads (2025); 30s–6h latency.
- **CT logs:** migrating to Static CT/tiled (Sunlight); Let's Encrypt's RFC 6962 logs are end-of-life.
- **Common Crawl:** about 2.16 billion pages/month (Oct 2026); batch only.
- **NLWeb:** launched May 2025; every instance is also an MCP server; Cloudflare one-click (Aug 2025).
- **MCP Registry:** preview Sept 2025; about 30k servers per a third-party count *[official GA/count unverified]*.
- **llms.txt:** roughly 6–28% of domains depending on the study; 97% of files get zero requests (Ahrefs).
- **Cloudflare:** pay per crawl (HTTP 402 + Web Bot Auth, beta July 2025), AI Index (beta Sept 2025). *"Search for Agents" as a named product is unverified, despite the earlier Gemini conversation mentioning it.*
- **Web Bot Auth:** IETF WG draft (Oct 2026).
- **x402:** reported 196M+ transactions cumulative, with a sharp drop in Oct 2026 *[secondary sources]*. Competing standards: Stripe/OpenAI ACP and Visa TAP.
- **RSL 1.0:** Dec 2025; `ai-index`/`ai-input`/`ai-all` usage categories.
- **Crossref Event Data:** shut down April 2026.
- **Brave Web Discovery Project:** opt-in, unlinkable browsing contribution to Brave's index (existence proof for the witness network).
- **Legal:** *hiQ v. LinkedIn* (2022); *Meta v. Bright Data* (2024, logged-out scraping OK); *X v. Bright Data* (2024, contract claims preempted); **_Reddit v. SerpApi/Perplexity_ (July 2026, DMCA anti-circumvention claims proceed)**; EU GPAI Code of Practice requires obeying robots.txt plus "best efforts" on other machine-readable opt-outs; *Kneschke v. LAION* (Hamburg, Dec 2025).

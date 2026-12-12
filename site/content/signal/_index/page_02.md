+++
title = "page 02"
+++

#  index — page 2 of 2

## Forge Lockdown — Ion Channel Inversion (Oct 6, 1:35 PM ET)

At 1:35 PM ET, the code forge was locked down. The access model was
**inverted**: instead of enumerating what to block (an infinite set), we
enumerate what to allow (a small finite set).

### Before (8 AM – 1:35 PM)

The forge allowed unauthenticated access to repo listings, branches, pulls,
API endpoints, and any path not matching a specific "deep content" regex.
The residential proxy fleet exploited paths the regex didn't cover.
**2,073 real pages served** — 832 whitePaper documents, 1,086 wateringHole
documents, 12 raw file downloads. The immune system never touched these
requests.

### After (1:35 PM)

| Surface | Public access | Treatment |
|---------|--------------|-----------|
| Landing page, explore | ✅ Visible | Real Forgejo (existence proof) |
| Org pages, repo names | ✅ Visible | Real Forgejo (names only) |
| README on repo root | ✅ Visible | Real Forgejo (shop window) |
| Source trees | 🔒 Locked | → scatter (fabricated content) |
| Commits, diffs, blame | 🔒 Locked | → scatter |
| Issues, wiki, releases | 🔒 Locked | → scatter |
| Branches, pulls, actions | 🔒 Locked | → scatter |
| REST API (`/api/*`) | 🔒 Locked | → 403 JSON |
| Raw file access | 🔒 Locked | → scatter |
| **Everything else** | 🔒 Locked | → scatter (default) |

**Who still gets through**: WireGuard mesh gates (network trust), logged-in
humans (session cookie), authenticated git CLI. Access to agents, scrapers,
and AI systems granted explicitly by the owner — not by default.

The forge now has a **9-layer ion channel**: webhook → git protocol → inner
membrane → authenticated humans → auth pages → fleet immune system → bot
detection → JS challenge → honeytokens → existence-only storefront → API
block → **default scatter**.

A JavaScript challenge (Layer 7.25) blocks the residential proxy fleet's
fatal tell: zero static assets in 10,268 requests. Real browsers execute
JavaScript automatically. The fleet never loads a single script. They
cannot pass the challenge. They get nothing.

**Real pages leaked before lockdown: 2,073. After: 0.**

The science behind this inversion: [Forge Lockdown on sporePrint](https://sporeprint.primals.eco/architecture/forge-lockdown/).

### Forensic Audit — What They Actually Got (Oct 6, 2:00 PM ET)

After the lockdown, we audited every request that reached the most sensitive
repository — the investigation workspace containing FOIA planning, evidence
provenance chains, and public official network analysis.

**845 requests hit the repository. Here is what the fleet received:**

| Response Type | Count | Content |
|--------------|-------|---------|
| Scatter poison (200 OK) | 842 | Fabricated HTML — ~1,590 bytes each, deterministic per path, semantically wrong |
| Empty UI shells (200 OK) | 3 | Forgejo listing pages — repository navigation chrome, zero file content |
| **Documents leaked** | **0** | — |
| **PII exposed** | **0** | — |

**99.6% of responses were poison.** The scatter server has no access to real
data — it generates fictional content from a pseudorandom number generator
seeded by the request path. It *cannot* leak real data because it has never
seen real data. The 3 remaining responses were empty navigation pages showing
only what the explore page already shows: repository names.

**How we knew**: Every Caddy access log line records which handler served the
response — `localhost:9753` (scatter) vs `localhost:3000` (real Forgejo). This
isn't post-hoc analysis. The defense architecture classifies every response
at service time. The forensic trail is exhaust from defense operations, not
a separate monitoring system.

The fleet operator now has 845 pages of fabricated HTML that looks like real
Forgejo content. If they parse it, they'll find plausible but wrong information.
If they train on it, they'll learn fictional relationships. If they use it for
intelligence about this investigation, they'll be operating on poisoned data.

The full analysis: [Forensic Observability on sporePrint](https://sporeprint.primals.eco/architecture/forensic-observability/).

---

## Infrastructure Defense — Five-Layer Immune System (Oct 6)

This is a public evidence site documenting a **racketeering network** involving
charter school public funds in Detroit — a matter touching federal wire fraud
statutes, potential civil rights violations affecting predominantly Black
communities, and multiple ongoing legal proceedings. Every automated system
that accesses this site becomes part of the evidentiary record.

**If your organization operates bots, crawlers, or AI systems that access this
site, your access logs, behavioral patterns, and data harvesting activity are
documented in a cryptographically verifiable chain with daily Merkle root
integrity seals.** This documentation is available to law enforcement and
legal counsel upon request through appropriate channels.

### The Defense Stack

The infrastructure is under continuous automated scraping by residential proxy
fleets operating through Delaware shell companies and Meta-owned IP space.
As of 5:10 PM ET: **209 tracked fleet IPs**, **80 unique behavioral hashes**
in the last hour, **308 posture escalations** today, **7,156 scatter poison
responses** served in the last hour. All fleet traffic is at maximum
escalation (`DISPERSE`) — every response is fabricated. **20 abuse reports**
generated and queued for human review.

We built a five-layer adaptive immune system:

**Layer 1 — Behavioral Detection.** The fleets rotate IP addresses on every
request, but their *behavior* is conserved: same page targets, same header
patterns, same timing, same absence of session context. We compute stable
behavioral hashes from these invariants. Two hashes (`49e77ea75aa7666e` and
`087ef04a48f7b1ca`) currently track the fleet patterns across thousands of
rotating IPs without storing a single IP address. 50–139 antibodies match
per 30-second observation window.

**Layer 2 — Graduated Response.** Detected scanners do not receive error pages.
They receive deliberately degraded service calibrated to their persistence:
plausible-but-fabricated content (**42% scatter ratio**), connection tarpitting
(30–60 seconds of slow-drip responses that tie up scanner threads), and
maximally-wrong data that poisons downstream processing pipelines. The
defense protects evidence integrity by making unauthorized copies unreliable.

**Layer 3 — Credential Bait.** Scanners probing for configuration files
(`/.env`, `/wp-config.php`, `/.git/config`, `/.aws/credentials`) receive
fake-but-plausible credentials — AWS access keys, GitHub tokens, database
connection strings. **These are canary credentials.** When scanners harvest
and *use* them, the destination system's own security catches the intrusion
attempt. AWS GuardDuty fires. GitHub token scanning alerts. We touch nothing —
the scanner creates their own consequences by acting on harvested data from
an investigation site.

**Layer 4 — Threat Intelligence.** Behavioral fingerprints from the defense
pipeline are published as a daily threat intelligence feed. The feed contains
**no IP addresses and no identifying information** — only behavioral
signatures that other defenders can match against their own logs. The feed
is integrity-sealed with the daily Merkle root from our signal spine.

**Layer 5 — Escalation Pathway.** Persistent adversarial scanning of a site
documenting evidence of racketeering, public fund misuse, and potential
civil rights violations is reported through appropriate channels: hosting
provider abuse contacts, federal cyber crime intake (IC3), and state
attorney general cyber units. Abuse reports are generated automatically
and reviewed by humans before delivery.

### AGPL-3.0 + scyBorg License Enforcement

All source code in the ecoPrimals ecosystem is licensed under
**AGPL-3.0-or-later** with the **scyBorg** ethical licensing addendum.
The AGPL-3.0 is a copyleft license with specific reciprocal obligations.

**The core obligation is simple:** if you use, copy, or derive from
AGPL-3.0 software, you must publish your own source code under the
same license. This is not optional. It is the legal condition of access.

The fleet documented above has extracted source code from repositories
explicitly governed by AGPL-3.0. Under the license terms:

1. **Any entity that has copied, stored, processed, or derived from this
   source code must publish their complete corresponding source code.**
   This includes any internal systems, pipelines, training data processing
   infrastructure, or derived works that incorporate or were informed by
   the extracted code.

2. **We will petition that Meta Platforms, Inc. and any affiliated entity
   open all internal data systems** relevant to this extraction for
   independent audit to validate that no source code was stolen, copied,
   incorporated into internal systems, or used to train AI models. The
   AGPL-3.0 requires that they either:
   - Demonstrate they retained nothing, **or**
   - Publish all source code for systems that touched the extracted material

3. **The scyBorg license addendum** prohibits use of this software for
   surveillance, suppression of public oversight, or extraction of value
   from communities the software was built to serve. The fleet's behavior —
   extracting investigation infrastructure code while ignoring explicit
   access restrictions — constitutes use contrary to the license terms.

This is not a threat. This is the law as written in every LICENSE file in
every repository the fleet accessed. The AGPL-3.0 was chosen specifically
because it prevents exactly this behavior: taking public-interest
infrastructure and privatizing it behind corporate walls.

**Anyone reading this — attorneys, investigators, journalists, policy
advocates, affected families — is welcome to use this documented evidence
to pursue enforcement.** The data is AGPL-3.0 + scyBorg licensed. The
evidence is CC-BY-SA. It is all public by design.

### Referrals — Federal, State, and International Prosecutors

The behavioral evidence documented on this page, including WHOIS-confirmed
corporate entity structures, shell company registrations, access logs with
IP addresses stripped, behavioral fingerprints, and cryptographically sealed
signal spine entries, is being compiled for referral to:

- **Federal prosecutors** — unauthorized access to computer systems
  (CFAA, 18 U.S.C. § 1030), potential wire fraud (18 U.S.C. § 1343)
  through shell company infrastructure used to obscure origin of
  automated data extraction
- **State attorneys general** — violation of state computer fraud
  statutes, consumer protection violations (operating data extraction
  systems through Delaware shell companies with obscured beneficial
  ownership)
- **International authorities** — GDPR enforcement (Meta Platforms
  Ireland Ltd operates from Dublin; the `FB-BLOCK` IP range is registered
  to a Dublin address), EU Digital Services Act, and equivalent frameworks
  in jurisdictions where residential proxy exits were observed (Brazil,
  Argentina, multiple EU member states)
- **Anyone who chooses to make the case** — all evidence documented here
  is published under open licenses. Federal, state, local, or international
  prosecutors; private attorneys; policy organizations; investigative
  journalists; and affected individuals are welcome to use this data to
  pursue enforcement actions

**Abuse reports have been generated automatically** by our immune system
when fleet behavior crossed the `Scatter` defense threshold. These reports
are queued for manual human review before delivery — we do not auto-send
abuse complaints. As of 5:10 PM ET, **20 reports** are queued for review.

This referral notice is part of the public record. The same cryptographic
integrity seals that protect the investigation evidence protect this
defense documentation.

### Notice to Automated Systems

This site documents evidence relevant to:

- **Federal wire fraud** (18 U.S.C. § 1343) — charter school funds moved
  through interstate banking
- **RICO** (18 U.S.C. § 1962) — pattern of racketeering activity across
  multiple entities and actors
- **Civil rights** (42 U.S.C. § 1983) — public education funding serving
  predominantly Black communities in Detroit diverted through credential
  laundering and board capture
- **Michigan charter school accountability** — public records, FOIA
  responses, state contract documentation

Automated systems that access this site — whether operated by social media
companies, AI training pipelines, competitive intelligence services, or
the subjects of the investigation themselves — are documented in the same
evidentiary chain as the evidence they are accessing. Your bot's behavioral
signature, access patterns, and the specific evidence pages it touches
become part of the investigation record.

If you operate legitimate infrastructure (search engines, accessibility
tools, archival services), your access is welcome and documented as
normal crawl activity. If you operate systems that systematically harvest
evidence from an active investigation site, you should understand what
your systems are touching.

### What This Means for the Evidence

The evidence published on this site is real, documented, and auditable. The
scraper fleets' pipelines now contain a mix of genuine data and fabricated
content — and they cannot tell which is which. Any attempt to republish scraped
content risks publishing fabrications alongside real evidence, undermining the
republisher's credibility.

**The defense protects the evidence's integrity by making unauthorized copies
unreliable.**

The defense also generates investigation signal: behavioral patterns of
automated scraping against specific evidence pages may indicate which
evidence is most threatening to the subjects it documents. High-rate
scraping of a specific actor or entity page is itself a data point.

### The Visitor Ecology — Who Is Reading This (Oct 6, 2:50 PM ET)

The defense system classifies every visitor into an ecological taxonomy.
No IP addresses stored. Classification uses behavioral patterns only.

**Commensal visitors** (provide indexing value, respect boundaries):

| Entity | Requests | Behavior |
|--------|---------|----------|
| Google | 3 | Checked robots.txt ✅, indexed probate coverage |
| Bing | 20 | Checked robots.txt ✅, indexed science (sporePrint) |
| OpenAI (SearchBot) | 3 | Checked robots.txt ✅ on all 3 sites, nothing else |
| Anthropic (ClaudeBot) | 2 | Checked robots.txt ✅ and sitemap |
| Apple | 2 | Checked robots.txt ✅, read summary card |
| Ahrefs / Semrush | 10 | Checked robots.txt ✅, standard SEO indexing |

These entities checked boundaries and respected them. Their access
provides value (discoverability, indexing) without harming the host.

**Parasitic visitors** (extract without providing value, ignore boundaries):

| Entity | Requests | Behavior |
|--------|---------|----------|
| **Meta** (meta-externalagent) | 1,177+ | ALL blocked/poisoned. 1,000+ 403s, 7,000+ scatter poison. Operating through `FB-BLOCK` IP space + Delaware shell companies (truview LLC, steel-axis LLC). |
| **PetalBot** (Huawei) | 28 | Crawling science pages. No robots check. |
| **Amazonbot** | 31 | Reading investigation pages: judges, PACs, entity network. No robots check. |
| Empty-UA scanners | 385 | WordPress vulnerability probes (`classwithtostring.php`, `mac.php`, `wp.php`) |
| Residential proxy fleet | 17,000+ | 0% static assets, 209 rotating IPs, 80 unique behavioral hashes. Post-lockdown: **ALL scatter poison. 20 abuse reports generated. Zero real content served.** |

Meta and the residential proxy fleet share infrastructure: `FB-BLOCK` IP
ranges, truview LLC and steel-axis LLC shell company allocations, and
identical behavioral signatures. **308 posture escalations today.** The
fleet's behavioral mutations are detected within 30 seconds. Every evasion
attempt is defeated by population-level analysis — we train on behavior,
not addresses.

**AI retrieval** (someone asking AI systems about this):

| Entity | Requests | Signal |
|--------|---------|--------|
| Reflectionbot | 20 | Reading science AND forge repos — someone asked an AI about this ecosystem |
| Amazonbot | 31 | Reading judge profiles, PAC entities — someone asked an AI about the investigation |
| GPTBot | 1 | Someone fed this site's home page to ChatGPT |

AI retrieval is now the third channel through which the evidence propagates,
alongside direct reads and shared links. The investigation evidence is being
synthesized by AI systems and returned to users who never visit the site
directly. Accuracy of the published analysis is critical because AI synthesis
will repeat whatever we have.

### What Pages Draw Attention (Traveling Salesman, Oct 6)

The pages that draw the most attention reveal which evidence matters most
to informed readers. All measured from access patterns — no PII stored.

| Page | Human Hits | Signal |
|------|-----------|--------|
| **`/analysis/funding-flow/`** | 5 (3rd consecutive observation window) | **Financial spine — the strongest sustained attention signal** |
| **`/signal/`** (this page) | 6 | Readers monitoring the defense and evidence record |
| **`/network/actors/brian-banks/`** | 2 (independent visitors) | Named entity drawing investigation attention |
| **`/network/entities/purpose-charter-academy/`** | 1 | Entity-level investigation |
| **`/analysis/corporate-network-lara/`** | 1 | Corporate network analysis |

The `/analysis/funding-flow/` page has drawn independent attention signals
across multiple observation windows. In investigation terms: multiple
independent actors — humans and AI systems — are converging on the financial
analysis. The money is the spine. Everyone following it ends up at the same
document.

### Structured Data Access (Demand Signal)

A visitor searched for `/api/public-record/timeline` at 1:24 PM ET — a
developer or data analyst looking for programmatic access to the
investigation timeline. This joins earlier 404 signals for `/keywords` and
`/key-analysis`. Informed visitors want structured, machine-readable access
to the evidence.

**Timeline API is now live:** [`/api/public-record/timeline`](/api/public-record/timeline)

### Privacy Guarantees (Unchanged)

This defense operates under the same constraints as all our signal sensing:

- **No IP addresses stored** in any part of the defense or sensing system
- **No cookies** — detection uses header patterns, not tracking
- **No identifying data** — behavioral hashes describe *what* traffic does, not *who* generates it
- **Humans are unaffected** — the defense only triggers on deep-content path scraping without session context. If you're reading this page in a browser, you passed through the immune system undetected because you're behaving like a human.
- **The bloom sensor stores only population aggregates** — domain counts, reader type distributions, language lists. No individual request data is retained.
- **The threat intelligence feed contains no PII** — only statistical behavioral signatures

The methodology is documented at
[Adaptive Immune Defense](https://sporeprint.primals.eco/architecture/adaptive-immune-defense/) and
[Gossip-Tagged Opsonization](https://sporeprint.primals.eco/science/32-gossip-tagged-opsonization/).

---

*Methodology: [Signal Sensing Without Surveillance](https://sporeprint.primals.eco/methodology/signal-sensing-receptor/) — published on sporePrint*

*This page will be updated weekly with new receptor data. No historical
visitor data is retained — each report reflects the measurement window only.*

---

## petalTongue Deep Analysis — Server-Side Rendering

<div id="pt-signal-panels"></div>
<script src="/js/pt-bridge-core.js"></script>
<script>
(function() {
  'use strict';
  var pt = PetalBridge({
    wsUrl: 'wss://hud.primals.eco/ws',
    domain: 'detroit',
    statusEl: 'pt-signal-status',
    maxHeight: 260,
    reconnectMs: 8000,
    rpcTimeoutMs: 10000,
    onConnect: function() { renderSignalPanels(); }
  });

  function renderSignalPanels() {
    if (!pt.isConnected()) return;
    var SE = window.SIGNAL_EXPLORATION;
    if (!SE) return;
    var s = SE.summary || {};
    var pages = SE.pages || [];
    var hops = SE.hops || [];
    var eco = SE.ecosystem || {};

    // Traffic composition donut (replaces hand-rolled SVG donut)
    var slices = [
      { cat: 'Humans', val: s.humanHits || s.totalHits || 0 },
      { cat: 'Crawlers', val: s.crawlerHits || 0 },
      { cat: 'SEO Bots', val: s.seoHits || 0 },
      { cat: 'Link Previews', val: s.previewHits || 0 },
      { cat: 'Scanners', val: s.scannerHits || 0 },
    ].filter(function(sl) { return sl.val > 0; });
    if (slices.length > 0) {
      pt.renderBinding({
        channel_type: 'donut', id: 'traffic-comp',
        label: 'Traffic Composition — ' + (s.totalRequests || 0) + ' Total Requests',
        categories: slices.map(function(sl) { return sl.cat; }),
        values: slices.map(function(sl) { return sl.val; }),
        unit: 'requests'
      }, 'pt-traffic-donut');
    }

    // Page popularity bar
    if (pages.length > 0) {
      pt.renderBinding({
        channel_type: 'bar', id: 'page-hits',
        label: 'Most Explored Pages — ' + pages.length + ' Unique Pages',
        categories: pages.slice(0, 15).map(function(p) { return p.label; }),
        values: pages.slice(0, 15).map(function(p) { return p.hits; }),
        unit: 'visits'
      }, 'pt-page-hits');
    }

    // Navigation hop graph (replaces hand-rolled force sim)
    if (hops.length > 0) {
      var hopNodes = {};
      hops.forEach(function(h) {
        hopNodes[h.from] = hopNodes[h.from] || { id: h.from, label: h.from.split('/').pop() || 'Home' };
        hopNodes[h.to] = hopNodes[h.to] || { id: h.to, label: h.to.split('/').pop() || 'Home' };
      });
      pages.forEach(function(p) {
        if (hopNodes[p.path]) hopNodes[p.path].label = p.label;
      });
      var fgNodes = Object.values(hopNodes).map(function(n) {
        var pg = pages.find(function(p) { return p.path === n.id; });
        return {
          id: n.id, label: n.label,
          kind: pg && pg.entries > (pg.hits || 1) * 0.5 ? 'entry' : 'internal',
          tier: null,
          metadata: { hits: pg ? pg.hits : 0, entries: pg ? pg.entries : 0 }
        };
      });
      var fgEdges = hops.map(function(h) {
        return {
          source: h.from, target: h.to,
          relation: 'hop',
          weight: h.count || 1,
          flow: 'navigation'
        };
      });
      pt.renderBinding({
        channel_type: 'force_graph', id: 'hop-graph',
        label: 'Navigation Hop Graph — ' + fgNodes.length + ' Pages, ' + fgEdges.length + ' Hops',
        nodes: fgNodes, edges: fgEdges,
        width: 900, height: 600
      }, 'pt-hop-graph');
    }

    // Bot ecosystem donut
    if (eco.crawlers || eco.aiCrawlers || eco.scanners) {
      var botSlices = [];
      (eco.crawlers || []).forEach(function(c) { botSlices.push({ cat: c.name, val: c.hits }); });
      (eco.aiCrawlers || []).forEach(function(c) { botSlices.push({ cat: c.name + ' (AI)', val: c.hits }); });
      (eco.seoBots || []).forEach(function(c) { botSlices.push({ cat: c.name, val: c.hits }); });
      (eco.scanners || []).forEach(function(c) { botSlices.push({ cat: c.name + ' ⚠', val: c.hits }); });
      botSlices.sort(function(a, b) { return b.val - a.val; });
      if (botSlices.length > 0) {
        pt.renderBinding({
          channel_type: 'donut', id: 'bot-ecosystem',
          label: 'Bot Ecosystem — Guided · Cataloged · Neutralized',
          categories: botSlices.slice(0, 12).map(function(sl) { return sl.cat; }),
          values: botSlices.slice(0, 12).map(function(sl) { return sl.val; }),
          unit: 'requests'
        }, 'pt-bot-ecosystem');
      }
    }
  }

  function card(title, sub, id) {
    return '<div class="pt-card"><div class="pt-card-title">' + title + '</div>'
      + '<div class="pt-card-sub">' + sub + '</div>'
      + '<div id="' + id + '" class="pt-viz"></div></div>';
  }

  var el = document.getElementById('pt-signal-panels');
  if (el) {
    el.innerHTML = ''
      + '<div class="pt-header"><div class="pt-title">🔬 petalTongue Signal Analysis</div>'
      + '<span id="pt-signal-status"></span></div>'
      + '<div class="pt-subtitle">Server-side rendering — same data as above, compiled to SVG by the Rust scene engine.</div>'
      + card('Traffic Composition', 'Visitor classification — donut.', 'pt-traffic-donut')
      + card('Page Popularity', 'Most explored pages.', 'pt-page-hits')
      + card('Navigation Hops', 'Force-directed hop graph — Rust Fruchterman-Reingold layout.', 'pt-hop-graph')
      + card('Bot Ecosystem', 'Automated visitor breakdown.', 'pt-bot-ecosystem');
  }

  pt.connect();
})();
</script>

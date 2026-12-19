---
domain: empowerx3.com
audited_at: 2026-12-11
reaudited_at: 2026-12-19
evidence: .seoagent/audit/evidence.md
findings_source: .seoagent/audit/findings.md
pages_audited: 27
capture_complete: true
---

# Technical SEO Audit — empowerx3.com

## 📊 Re-audit 2026-12-19 (live crawl + GSC refresh)

**Live crawl:** 27/27 pages captured from https://empowerx3.com (complete). Machine findings: **0 confirmed technical findings**. Every indexable page passes title, meta description, canonical, Open Graph, Twitter card, JSON-LD, single-H1, alt-text and server-render checks. robots.txt and sitemap (21 URLs; noindex privacy/terms excluded) clean; 6 excluded pages are intentional (noindex: /privacy, /terms, /thank-you; robots Disallow: /portal*). Evidence: `.seoagent/audit/findings.md`, `.seoagent/audit/evidence.md`.

**GSC indexing coverage:** **18 indexed / 21 inspected sitemap URLs (86%)**, 3 not indexed — up from 7/21 (33%) on 2026-12-11 and 17/23 (74%) earlier today. Evidence: `.seoagent/audit/indexing.md`.

- **✅ Fixed since 2026-12-11 / earlier today:** 18 sitemap URLs now indexed; `/education/wake-up-tired-after-8-hours` now indexed; `/privacy` and `/terms` removed from sitemap (noindex); `/contact` removed.
- **⚠️ Still open (GSC, Confirmed — Evidence: indexing.md § Not indexed):**
  - `https://empowerx3.com/education/how-to-choose-a-biohacking-wellness-center-in-texas/` — "Crawled - currently not indexed" (last crawl 2026-12-12). In-content links were added 2026-12-19 from pillar, /solutions, /tools, /biohacking-lakeway; next: request indexing in GSC.
  - `https://empowerx3.com/book/` and `https://empowerx3.com/book-exopod/` — "Alternate page with proper canonical tag" (GSC last crawl 2026-12-11, before today's fix). Canonical/sitemap/redirects standardized to trailing-slash URLs today; pending Google recrawl to verify.
- **Google Analytics 4 connected 2026-12-19** — property `524268113` (`empowerx3-analytics`), queried via Analytics Data API as `gary.brandt@empowerx3.com` using local OAuth client `~/.config/ga4/oauth-client.json` + ADC. Evidence: GA4 Data API runReport 2026-12-19 (America/Chicago timezone).
  - **Last 28 days (Nov 19–Dec 19, before today's tracking changes):** 219 active users · 263 sessions · 391 pageviews · 16.3% engagement · 69s avg session · 0 key events. Previous 28 days: 282 users · 361 sessions · 709 views · 42.4% engagement · 179s avg session.
  - **Channels (28d):** Direct 238 sessions (13.9% engagement), Organic Search 11 (54.5%), Referral 11, AI Assistant 2, Unassigned 1. ~90% Direct with low engagement; datacenter cities (Council Bluffs, Singapore, Amsterdam, Ashburn, Prague, San Jose) suggest bot/unqualified traffic.
  - **Organic search is tiny:** 11 sessions / 9 users in 28 days (90d organic landing pages: / 16 sessions, /tools/ 8, /genetic-meal-prep/ 2, one education article 1).
- **✅ Traffic-quality & conversion tracking fixes deployed 2026-12-19 (commits 6688a2f, 0419907, 4691921, 50192c5, 50e1ab9):**
  - Switched from GTM container `GTM-MKZPN74V` (only held the GA4 pageview tag; no GTM account access for Gary) to direct `gtag.js` on production hostnames only → preview `pages.dev` traffic no longer tracked; custom events send straight to GA4 without GTM tags.
  - Events live: `generate_lead` (/thank-you), `booking_intent` (clicks to /book or /book-exopod), `booking_click` (Google Calendar booking links), `contact_click` (mailto/tel), `symptom_checker_complete` (/education symptom checker).
  - GA4 key events created (Confirmed via Admin API): `generate_lead`, `booking_intent`, `booking_click`, `contact_click` (plus existing `purchase`); retention raised 2 months → 14 months. Evidence: GA4 Admin API 2026-12-19.
  - Sitemap cleaned (21 URLs, privacy/terms removed), exact-match trailing-slash canonical consistency (`/book` → 301 `/book/`, sitemap and canonical tags trailing slash; `/book/` and `/book-exopod/` now 200).
  - In-content internal links added to both not-indexed articles from pillar, /solutions, /tools, /biohacking-lakeway, /gut-rebuild, digestion-energy, why-probiotics-didnt-work, why-am-i-bloated-every-afternoon.
  - Titles >60 chars and meta descriptions >160 chars trimmed across 17 pages.
- **Remaining traffic-quality notes:** `wp.empowerx3.com` is a live default WordPress install (6 sessions/90d in GA4; no GTM in its HTML) — consider taking it down or noindexing it (it is also the fallback GraphQL endpoint in `src/lib/graphql.ts`); GA4 Data Filters aren't exposed by the Admin API (set an exclude-hostname filter in GA4 UI if desired); `/contact` hits in 28d were pre-Dec-11 redirect removal (0 in Dec 12–19 per GA4 query).
- **Evidence gaps / next levers:**
  - **Organic visibility is still near zero:** GSC shows ~70 total impressions across all pages in pages.md (top page: 10 impressions) and 1 click. The site is indexed but not yet ranking for meaningful queries — content depth + keyword targeting (see keywords.md easy wins: "medical weight loss program" 3,600 vol / KD 18, "body mind spirit wellness" 210 / 14, "whole person wellness" 90 / 18) is the main growth opportunity.
  - **A PDF is getting GSC impressions:** `https://empowerx3.com/Expected results and timeline_ ExoPod (2) (002).pdf` (1 impression, pos 2.0) — rename/redirect to a clean URL or convert into an HTML page.
  - **5 cloud briefs pending** in `.seoagent/briefs/` (PILLAR + 2 SUB + 2 LONGTAIL in the whole-person-longevity cluster) — roadmap items awaiting writing.

Crawled https://empowerx3.com live on 2026-12-11 (25/25 pages captured, complete). All findings are **Confirmed** against `.seoagent/audit/evidence.md` unless labeled otherwise.

## 📊 Since Last Audit (same-day re-audit after deploy)

- **✅ Fixed (5):**
  1. `/sitemap.xml` now 301s → `/sitemap-index.xml` (was 404) — Evidence: live fetch 2026-12-11
  2. `/empower-core/Main.dc` (and `/empower-core/*`) now 301s → `/solutions`; design mockup moved out of `public/` → `docs/empower-core-design/` — Evidence: live fetch 2026-12-11
  3. Missing canonical — resolved (mockup page unshipped) — Evidence: rollup "Pages missing canonical: none"
  4. Missing meta description — resolved — Evidence: rollup "Pages missing meta description: none"
  5. Zero-JSON-LD page — resolved for indexable pages (mockup unshipped) — Evidence: rollup lists only portal pages (noindex by design)
- **🆕 New:** `/education/the-complete-empowerx3-guide-to-whole-person-longevity` deployed — HTTP 200, 1,821 body words, title/meta/canonical/JSON-LD all present (Evidence: evidence.md § that URL). Sitemap now carries 21 URLs.
- **⚠️ Regressions:** none.

## Open findings from the latest crawl

Machine-generated findings report: **no confirmed findings**. Rollup gaps are limited to `/portal*` pages (noindex + robots.txt `Disallow: /portal` by design — no action).

## Indexing Coverage (GSC — connected 2026-12-11)

Authoritative URL Inspection verdicts for property `sc-domain:empowerx3.com`: **7 indexed / 14 not indexed of 21 sitemap URLs (33%)**. Evidence: `.seoagent/audit/indexing.md`.

### 7. [High] Indexing coverage is low (33% of sitemap URLs)

**Confirmed** · Evidence: indexing.md § frontmatter (7 indexed / 21 inspected)

- **"URL is unknown to Google" (5):** /book-exopod, /gut-rebuild, /education/wake-up-tired-after-8-hours, /education/why-detox-made-me-feel-worse, /education/the-complete-empowerx3-guide-to-whole-person-longevity (new — deployed today). These are in the sitemap but Google hasn't discovered them yet.
  - Fix: request indexing in GSC for this group (fastest), and keep them linked from indexed pages.
- **"Discovered - currently not indexed" (6):** /book, /education/brain-fog-after-water-damage, /education/mystery-fatigue, /education/why-am-i-bloated-every-afternoon, /education/why-do-i-feel-better-when-i-leave-my-house, /education/why-probiotics-didnt-work.
  - Fix: strengthen internal links to these from indexed pages (they're linked from /education/ index which IS indexed — add 1–2 more in-context links from /solutions and /tools), then request indexing. Google saw them and held off; more link context helps it commit.
- **Expected exclusions (2):** /privacy and /terms — "Excluded by 'noindex' tag". No action.

### 8. [Medium] /contact is treated as an alternate page by Google

**Confirmed** · Evidence: indexing.md § Not indexed — /contact "Alternate page with proper canonical tag" (fetched SUCCESSFUL, robots ALLOWED, last crawl 2026-11-27)

- The page serves a self-referencing canonical, but Google considers it a duplicate of another page it chose instead. /contact and /book are both booking pages; Google likely canonicalized one.
- Fix: check the GSC URL Inspection report for /contact to see the chosen canonical, then make the two booking pages distinct (different purpose copy) or point one at the other deliberately.

## Core Web Vitals (Lighthouse lab, mobile emulation — 2026-12-11, local machine)

Lab values for https://empowerx3.com/ (PageSpeed API quota was exhausted; Lighthouse run locally against the live site):

- **LCP: 2.6 s** — right at the "needs improvement" boundary (>2.5 s). Medium. Suspect: the full-screen hero video (autoplay `gary-hero.mp4` + poster `/exopod1.webp`) competes with the H1 for the LCP slot on mobile.
- **TBT: 610 ms** — well above the <200 ms target; medium. INP on real devices will likely land "needs improvement". Unused JavaScript flagged.
- **CLS: 0.034** — passes (<0.1).
- FCP 1.8 s, Speed Index 2.5 s, TTI 7.9 s. Lighthouse perf score: 80.

Fixes (homepage is a designed page — apply with owner sign-off):
1. Don't autoplay the hero video on mobile: poster + `preload="none"` until interaction, so the LCP image paints without the mp4 competing for bandwidth.
2. Trim/defer portal + platform scripts on the homepage; inline the critical CSS above the fold.
3. Consider compressing `gary-hero.mp4` or swapping in a short loop; re-measure after each change.

## Remaining open items (not crawl findings)

### 6. [Medium] No OKF bundle served at /.well-known/okf/index.md

**Confirmed** · Live fetch 2026-12-11: `https://empowerx3.com/.well-known/okf/index.md` → HTTP 404

- `.seoagent/okf/` is still the scaffold. Fix: fill it, `seoagent okf validate`, sync publishes. On roadmap.

## Pages excluded from search on purpose (no action)

- noindex: /terms, /privacy, /thank-you
- robots.txt Disallow: /portal, /portal/login, /portal/logout

## Checks that PASS (re-crawl)

- robots.txt: 200, absolute Sitemap declaration, /portal + /api disallowed, AI crawlers allowed, training bots blocked by Cloudflare managed rules.
- All 21 indexable pages: title, meta description, canonical, OG, Twitter card, JSON-LD — including the new PILLAR article.
- Zero multiple-H1 pages, zero images missing alt, no empty renders, no client shells.
- /llms.txt: HTTP 200 live. http→https fine.

## Not verified

- **Indexing coverage (GSC):** not verified — needs the free `seoagent login` (connects Search Console).
- Core Web Vitals: not measured.

## Roadmap

See `.seoagent/roadmap.md`.

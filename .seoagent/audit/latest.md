---
domain: empowerx3.com
audited_at: 2026-12-11
reaudited_at: 2026-12-11
evidence: .seoagent/audit/evidence.md
findings_source: .seoagent/audit/findings.md
pages_audited: 25
capture_complete: true
---

# Technical SEO Audit — empowerx3.com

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

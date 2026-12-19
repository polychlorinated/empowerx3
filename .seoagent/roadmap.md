# SEO Roadmap — empowerx3.com

Generated 2026-12-11 from the Phase 1 audit (evidence: .seoagent/audit/evidence.md).

## High

- [x] Add 301 `/sitemap.xml` → `/sitemap-index.xml` (public/_redirects) — done 2026-12-11, deploys with site
- [x] Unship design mockup `/empower-core/*` → 301 to `/solutions`; folder moved to docs/empower-core-design/ — done 2026-12-11, deploys with site
- [x] Commit + deploy current repo state (redirects + PILLAR article + llms.txt refresh), then re-run `seoagent crawl` to confirm /sitemap.xml and /empower-core 301s live — done 2026-12-11 (commit c89ee8b, deployed, re-crawl clean)

## Re-audit 2026-12-19 — open opportunities

- [x] Strengthen in-content internal links to `/education/how-to-choose-a-biohacking-wellness-center-in-texas` and `/education/wake-up-tired-after-8-hours` from indexed pages — done 2026-12-19; `wake-up-tired-after-8-hours` now indexed; one page still "Crawled - currently not indexed" — request indexing in GSC
- [x] Fix `/book` and `/book-exopod` canonical alternates — done 2026-12-19: trailing-slash canonical + sitemap + 301 standardization (pending Google recrawl)
- [x] Connect Google Analytics 4 — done 2026-12-19: property 524268113 queried via OAuth client + ADC as gary.brandt@empowerx3.com
- [x] Set up GA4 key events/conversion tracking — done 2026-12-19: generate_lead, booking_intent, booking_click, contact_click created; direct gtag.js events live on production; retention raised to 14 months
- [x] Filter bot/internal traffic — done partially: production-only gtag (stops pages.dev), no GTM; wp.empowerx3.com still tracked (6 sessions/90d — GA4 UI data filter recommended) and datacenter/direct bot traffic is a GA4 data-quality caveat in reporting
- [x] Check /contact traffic remnants — Confirmed 0 views Dec 12–19 after 301; earlier 28d views predate redirect
- [ ] Take down or noindex `wp.empowerx3.com` default WordPress install (also fallback GraphQL endpoint in src/lib/graphql.ts)
- [ ] Target keyword easy wins: "medical weight loss program" (3,600 vol / KD 18), "body mind spirit wellness" (210 / 14), "whole person wellness" (90 / 18)
- [ ] Write the 5 pending cloud briefs (whole-person-longevity cluster)
- [ ] Clean up PDF URL `/Expected results and timeline_ ExoPod (2) (002).pdf` showing in GSC — move to a clean path or convert to an HTML page

## Medium

- [x] Connect Search Console (`seoagent login` then `seoagent gsc connect`), run `seoagent indexing` for indexing coverage — done 2026-12-11: 7/21 indexed (33%), see audit/latest.md § 7–8
- [ ] Request indexing in GSC for the 5 "URL is unknown to Google" pages (/book-exopod, /gut-rebuild, /education/wake-up-tired-after-8-hours, /education/why-detox-made-me-feel-worse, /education/the-complete-empowerx3-guide-to-whole-person-longevity)
- [ ] Add 1–2 in-context internal links from /solutions and /tools to the 6 "Discovered - currently not indexed" education pages, then request indexing
- [x] Resolve /contact canonical alternate (check chosen canonical in GSC; differentiate /contact vs /book or consolidate) — done 2026-12-11: form merged into /book (calendar + form + ContactPage schema), /contact 301s to /book, nav/footer/tools/education/terms/privacy links updated, /contact removed from sitemap
- [x] Fill `.seoagent/okf/` bundle (references/open-knowledge-format.md), `seoagent okf validate`, sync to publish at /.well-known/okf/ — done 2026-12-11: 13 files, validated, live at /.well-known/okf/index.md (200)
- [x] Write the next brief: how-empowerx3s-medical-weight-loss-coaching-starts-with-your-biology.md (SUB) — done 2026-12-11: published live, tracked, pillar links to it
- [x] Confirm GitHub app connection (`seoagent github status`) — connected: polychlorinated/empowerx3, setup PR #1 merged; weekday PRs active

## Low

- [x] Measure Core Web Vitals (LCP/CLS/INP) via PageSpeed Insights — measured 2026-12-11 with local Lighthouse (PSI quota exhausted): LCP 2.6s, TBT 610ms, CLS 0.034, score 80. See audit/latest.md § Core Web Vitals.
- [ ] Fix homepage CWV: no hero-video autoplay on mobile (poster + preload none), trim unused JS, then re-measure
- [ ] `seoagent citations` once Claude login/ANTHROPIC_API_KEY is available (blocked 2026-12-11: no Claude Code session)

## Cluster plan (cloud-managed — pulled via sync)

Cluster: Whole-Person Longevity and Medical Wellness
- [x] PILLAR  the-complete-empowerx3-guide-to-whole-person-longevity — "integrated longevity coaching" (written; deploy pending)
- [ ] SUB     how-empowerx3s-medical-weight-loss-coaching-starts-with-your-biology
- [ ] SUB     how-to-build-a-personalized-longevity-plan-with-your-dna-and-blood-work
- [ ] LONGTAIL peptide-therapy-at-empowerx3-a-practical-guide-for-longevity-clients
- [ ] LONGTAIL the-empowerx3-exopod-experience-an-honest-look-at-cellular-recovery

# SEO Roadmap — empowerx3.com

Generated 2026-12-11 from the Phase 1 audit (evidence: .seoagent/audit/evidence.md).

## High

- [x] Add 301 `/sitemap.xml` → `/sitemap-index.xml` (public/_redirects) — done 2026-12-11, deploys with site
- [x] Unship design mockup `/empower-core/*` → 301 to `/solutions`; folder moved to docs/empower-core-design/ — done 2026-12-11, deploys with site
- [x] Commit + deploy current repo state (redirects + PILLAR article + llms.txt refresh), then re-run `seoagent crawl` to confirm /sitemap.xml and /empower-core 301s live — done 2026-12-11 (commit c89ee8b, deployed, re-crawl clean)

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

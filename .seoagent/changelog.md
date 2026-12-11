# Changelog

- [2026-12-11] SEOAgent setup for empowerx3.com (CLI 1.154.0): init + first sync, publishing target recorded (mdx_sync → src/pages/education), context.md drafted, cron schedule added.
- [2026-12-11] Published PILLAR article: The Complete EmpowerX3 Guide to Whole-Person Longevity (src/pages/education/the-complete-empowerx3-guide-to-whole-person-longevity.astro); inbound links from /education, wake-up-tired, why-am-i-bloated-every-afternoon; tracked in content.
- [2026-12-11] Audit completed: 25 pages, 6 findings (0 critical, 1 high, 5 medium). Fixed: /sitemap.xml 301 → /sitemap-index.xml; /empower-core/* 301 → /solutions + mockup moved out of public/.
- [2026-12-11] Deployed (commit c89ee8b) + re-audit: 0 confirmed findings. Fixed (5): sitemap 301, empower-core 301 + unshipped mockup, canonical/meta/JSON-LD gaps closed. New: PILLAR article live (200, 1,821 words). Open: OKF bundle, GSC indexing coverage.
- [2026-12-11] GSC connected (sc-domain:empowerx3.com, siteOwner). Indexing coverage: 7/21 (33%) — 5 unknown to Google, 6 discovered-not-indexed, 2 noindex (expected), 1 canonical alternate (/contact). Findings 7–8 in audit/latest.md.
- [2026-12-11] Internal links added from /solutions, /tools, /education/digestion-energy, /mold-recovery to the not-indexed education articles (commit 376e0e9, deployed).
- [2026-12-11] Merged /contact into /book (calendar + form + "What Happens on the Call" + ContactPage schema); /contact → /book 301; nav/footer/tools/education/terms/privacy links updated; contact.astro removed (commits 4b57f8a, 42871a3, deployed). Re-crawl: no confirmed findings.
- [2026-12-11] OKF bundle filled and published (13 files: Organization index, 7 concepts, 3 FAQs, 1 article, log) → live at /.well-known/okf/index.md (200). Commit e51f9b2.
- [2026-12-11] Sub-pillar published: how-empowerx3s-medical-weight-loss-coaching-starts-with-your-biology (~1,700 words, "medical weight loss program"). Links up to pillar twice; pillar links down. Tracked. Commit e51f9b2.
- [2026-12-11] GitHub app connected (polychlorinated/empowerx3); setup PR #1 merged into main; .seoagent/ state committed to repo (bee7122). Indexing re-check: 15/20 (75%).
- [2026-12-11] Core Web Vitals measured (local Lighthouse, mobile): LCP 2.6s, TBT 610ms, CLS 0.034, perf 80. citations blocked: no Claude login/ANTHROPIC_API_KEY.
- [2026-12-11] Citations baseline (Claude web-grounded, 6 queries): 1/6 cited. Only citation is https://empowerx3.com/biohacking-lakeway/ which now 404s live — dead cited URL; check whether Lakeway page was removed and should be restored. Missed queries logged in .seoagent/citations/scorecard.md.
- [2026-12-11] Rebuilt /biohacking-lakeway (200 live): services serve Lakeway, retail store closed, appointment-only Marble Falls office. Footer link added. Homepage mobile hero now uses the poster image instead of the 22MB autoplay video: LCP 2.6s→1.9s, TBT 610→190ms, perf 80→96.
- [2026-12-11] Published biohacking wellness center selection guide (how-to-choose-a-biohacking-wellness-center-in-texas). Weekly citations cron added (Mon 09:15, 6 queries, claude-sonnet-4-6).

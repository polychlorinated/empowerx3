---
domain: empowerx3.com
site_type: saas
language: en
initialized_at: "2026-12-11T16:26:39.728Z"
seoagent_version: 1.154.0
skill_version: 1.154.0
install_id: fef59f34-79ed-46ef-b652-0403962af107
image_provider: openai
public_dir: public
site_source: repo
schedule: "cron \\"0 9 * * 1-5 cd /Users/andrewcampbell/empowerx3 && seoagent sync --silent\\", weekdays 09:00"
publishing:
  strategy: mdx_sync
  blog_path: /education
  content_dir: src/pages/education
  setup_status: done
  notes: Articles are .astro pages using EducationArticleLayout; list new ones in src/pages/education.astro. Verified live /education returns 200 on 2026-12-11.
skill_hash: 1856a0a36d2e941953eeaec281400ec64ee26a1137e93c9bcbdcc4641fccfde0
facts_checked_commit: 2b3874d7ee89e709d151db1ac33dfcd4ee680461
facts_checked_at: "2026-12-19T19:32:46.939Z"
---
# SEOAgent Project — empowerx3.com

This file holds project-level configuration for the SEOAgent skill.
The skill reads it on every session to know which domain it is working on.

Initialized 2026-12-11T16:26:39.728Z with seoagent 1.154.0.

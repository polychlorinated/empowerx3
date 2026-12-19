---
domain: empowerx3.com
origin: https://empowerx3.com
origin_source: domain
source_render: false
captured_at: 2026-12-19T21:41:01.305Z
pages_crawled: 27
pages_discovered: 27
pages_captured: 27
capture_complete: true
note: >-
  Live-crawl evidence base. Every fact here was fetched from the live site.
  The audit must ground all Confirmed claims on THIS file, never on repo
  source or priors. Do NOT recommend adding schema / robots rules /
  canonical tags that already appear below.
---

# Live-Crawl Evidence — empowerx3.com

**Crawled origin:** https://empowerx3.com at 2026-12-19T21:41:01.305Z

## robots.txt (Confirmed)
- Fetched: HTTP 200
- Disallow rules present: `/`, `/portal`, `/api`
- Sitemap declarations: https://empowerx3.com/sitemap-index.xml
- Raw contents:
```
# As a condition of accessing this website, you agree to abide by the following
# content signals:

# (a)  If a Content-Signal = yes, you may collect content for the corresponding
#      use.
# (b)  If a Content-Signal = no, you may not collect content for the
#      corresponding use.
# (c)  If the website operator does not include a Content-Signal for a
#      corresponding use, the website operator neither grants nor restricts
#      permission via Content-Signal with respect to the corresponding use.

# The content signals and their meanings are:

# search:   building a search index and providing search results (e.g., returning
#           hyperlinks and short excerpts from your website's contents). Search does not
#           include providing AI-generated search summaries.
# ai-input: inputting content into one or more AI models (e.g., retrieval
#           augmented generation, grounding, or other real-time taking of content for
#           generative AI search answers).
# ai-train: training or fine-tuning AI models.
# use:      how AI systems may consume the content (immediate, reference, or full).

# ANY RESTRICTIONS EXPRESSED VIA CONTENT SIGNALS ARE EXPRESS RESERVATIONS OF
# RIGHTS UNDER ARTICLE 4 OF THE EUROPEAN UNION DIRECTIVE 2019/790 ON COPYRIGHT
# AND RELATED RIGHTS IN THE DIGITAL SINGLE MARKET.

# BEGIN Cloudflare Managed content


User-agent: *
Content-Signal: search=yes,ai-train=no,use=reference
Allow: /

# Training crawlers
User-agent: Amazonbot
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: Bytespider
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Diffbot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: GPTBot
Disallow: /

User-agent: omgili
Disallow: /

User-agent: anthropic-ai
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: cohere-ai
Disallow: /

User-agent: MistralAI-Training
Disallow: /

User-agent: meta-externalagent
Disallow: /

User-agent: GoogleOther
Disallow: /

User-agent: Baiduspider
Disallow: /

User-agent: PetalBot
Disallow: /

User-agent: AwarioSmartBot
User-agent: AwarioRssBot
Disallow: /

User-agent: Google-CloudVertexBot
Disallow: /

User-agent: QualifiedBot
Disallow: /

User-agent: Cotoyogi
Disallow: /

User-agent: ICC-Crawler
Disallow: /

User-agent: atlassian-bot
Disallow: /

User-agent: FishBot
Disallow: /

User-agent: BorderxBot
Disallow: /

User-agent: NavuBot
Disallow: /

User-agent: SemrushBot-SWA
Disallow: /

User-agent: WARDBot
Disallow: /

User-agent: magpie-crawler
Disallow: /

User-agent: KimiBot
Disallow: /

User-agent: CitibotSiteCrawler
Disallow: /

# END Cloudflare Managed Content

# ── Search engine crawlers ─────────────────────────────────────
User-agent: Googlebot
User-agent: Googlebot-Image
User-agent: Googlebot-News
User-agent: Bingbot
User-agent: DuckDuckBot
User-agent: Slurp
User-agent: YandexBot
User-agent: Baiduspider
User-agent: Applebot
User-agent: Applebot-Extended
User-agent: Google-Extended
Allow: /
Disallow: /portal
Disallow: /api

# ── AI assistant & search crawlers ────────────────────────────────
# OpenAI — ChatGPT browsing, SearchGPT, and training crawler
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: GPTBot
Allow: /
Disallow: /portal
Disallow: /api

# Perplexity AI
User-agent: PerplexityBot
Allow: /
Disallow: /portal
Disallow: /api

# Anthropic — Claude & ClaudeBot
User-agent: ClaudeBot
User-agent: Claude-Web
User-agent: anthropic-ai
Allow: /
Disallow: /portal
Disallow: /api

# Meta AI (Llama), Cohere, and Common Crawl (used to train many LLMs)
User-agent: meta-externalagent
User-agent: cohere-ai
User-agent: CCBot
Allow: /
Disallow: /portal
Disallow: /api

# ── Default fallback ─────────────────────────────────────────────
User-agent: *
Allow: /
Disallow: /portal
Disallow: /api

Sitemap: https://empowerx3.com/sitemap-index.xml

# ── AI language models: plain-text index of this site ────────────
# See https://empowerx3.com/llms.txt
```

## sitemap.xml (Confirmed)
- **21 URLs**, 0 blog/article posts
- Sitemap INDEX: 1 of 1 child sitemap read; the URL count above is the pages they declare (child `.xml` files are not pages and were not crawled)
- Other sitemaps robots.txt declares: 1 of 1 read (https://empowerx3.com/sitemap-index.xml), **21 more URLs**. A page listed there IS in the site's sitemaps
  - No blog posts are in the sitemap — if the site has a blog, its posts are not discoverable this way (report as a finding, Confirmed).

## Site-wide rollup (Confirmed)
- **Pages missing canonical:** _(none — all pages pass)_
- **Pages missing meta description:** _(none — all pages pass)_
- **Pages with multiple H1s:** _(none — all pages pass)_
- **Pages with no structured data (zero JSON-LD):** https://empowerx3.com/portal, https://empowerx3.com/portal/login, https://empowerx3.com/portal/logout
- **Images missing alt:** _(none — every crawled image has an alt attribute)_

## https://empowerx3.com/
- HTTP 200 · 523 body words
- **title:** Longevity Coach Marble Falls TX | EmpowerX3 Core Program
- **meta description:** EmpowerX3 is Marble Falls' longevity coaching center. The Core Program maps your DNA and blood work, then builds a meal plan from your results.
- **h1(s):** `A Longevity Coach Who Lets Your Body Lead Your Healing`
- **canonical:** `https://empowerx3.com/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 6 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/biohacking-lakeway
- HTTP 200 · 369 body words
- **title:** Biohacking Lakeway TX | EmpowerX3 ExoPod & Coaching
- **meta description:** EmpowerX3 serves Lakeway, TX with ExoPod cellular recovery, longevity coaching and DNA-based wellness. By appointment at our Marble Falls office.
- **h1(s):** `Biohacking Lakeway: The ExoPod & Longevity Coaching`
- **canonical:** `https://empowerx3.com/biohacking-lakeway/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Service`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/book-exopod
- HTTP 200 · 48 body words
- **title:** Book an ExoPod Session — EmpowerX3
- **meta description:** Book your ExoPod 10-in-1 cellular recovery session at the EmpowerX3 Longevity Center in Marble Falls, TX. Ten therapies in one 30-minute session.
- **h1(s):** `Book Your ExoPod Session`
- **canonical:** `https://empowerx3.com/book-exopod/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/book
- HTTP 200 · 185 body words
- **title:** Book a 20-Minute Discovery Call — EmpowerX3
- **meta description:** Book your free 20-minute discovery call with Gary. Map out your cellular health route and learn what an EmpowerX3 program looks like for your specific goals.
- **h1(s):** `Book Your 20-Minute Discovery Call`
- **canonical:** `https://empowerx3.com/book/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `ContactPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education
- HTTP 200 · 1115 body words
- **title:** Fatigue, Brain Fog & Gut Issues: Where to Start | EmpowerX3
- **meta description:** Tired, foggy, bloated or crashing — and no one can tell you why? Take the 60-second symptom check and read the guide that matches.
- **h1(s):** `What's Draining You?`
- **canonical:** `https://empowerx3.com/education/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/brain-fog-after-water-damage
- HTTP 200 · 946 body words
- **title:** Brain Fog After Water Damage: Why It Lingers (and What Helps)
- **meta description:** The leak is fixed and the drywall replaced — but brain fog, fatigue and headaches linger. Why symptoms persist after water damage, and what helps.
- **h1(s):** `Brain Fog After Water Damage: Why It Lingers (and What Helps)`
- **canonical:** `https://empowerx3.com/education/brain-fog-after-water-damage/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/digestion-energy
- HTTP 200 · 936 body words
- **title:** Bloated, Crashing & Running on Caffeine? | EmpowerX3
- **meta description:** Bloating, a 2 p.m. crash, unrefreshing sleep, cravings that win. If two or more sound familiar, your gut may be the bottleneck.
- **h1(s):** `Bloated, Crashing & Running on Caffeine`
- **canonical:** `https://empowerx3.com/education/digestion-energy/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/how-empowerx3s-medical-weight-loss-coaching-starts-with-your-biology
- HTTP 200 · 1312 body words
- **title:** Medical Weight Loss Coaching Built on Biology | EmpowerX3
- **meta description:** EmpowerX3's medical weight loss program starts with your DNA and blood work, not calorie math. Medically guided and built around your results.
- **h1(s):** `Medical Weight Loss Coaching Built on Biology | EmpowerX3`
- **canonical:** `https://empowerx3.com/education/how-empowerx3s-medical-weight-loss-coaching-starts-with-your-biology/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/how-to-choose-a-biohacking-wellness-center-in-texas
- HTTP 200 · 1024 body words
- **title:** How to Choose a Biohacking Wellness Center in Texas
- **meta description:** Choosing a biohacking wellness center in Texas? Compare what matters: genetic testing, medical supervision for peptides, recovery tech, and coaching.
- **h1(s):** `How to Choose a Biohacking Wellness Center in Texas`
- **canonical:** `https://empowerx3.com/education/how-to-choose-a-biohacking-wellness-center-in-texas/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/mystery-fatigue
- HTTP 200 · 997 body words
- **title:** Always Tired & Foggy? Your Home Might Be the Problem
- **meta description:** Tired, foggy and no one can explain why? If symptoms ease when you leave home and return, your environment may be part of the story.
- **h1(s):** `Tired, Foggy & No One Can Tell You Why`
- **canonical:** `https://empowerx3.com/education/mystery-fatigue/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/the-complete-empowerx3-guide-to-whole-person-longevity
- HTTP 200 · 1877 body words
- **title:** The Complete EmpowerX3 Guide to Whole-Person Longevity
- **meta description:** Integrated longevity coaching explained: how EmpowerX3 maps your DNA and blood work, then layers peptides, medical weight loss, the ExoPod and coaching.
- **h1(s):** `The Complete EmpowerX3 Guide to Whole-Person Longevity`
- **canonical:** `https://empowerx3.com/education/the-complete-empowerx3-guide-to-whole-person-longevity/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/wake-up-tired-after-8-hours
- HTTP 200 · 919 body words
- **title:** Waking Up Tired After 8 Hours? Your Sleep Isn't Telling You
- **meta description:** You sleep 8 hours and wake up unrefreshed. Here's the gut connection most sleep advice misses — and how a lab-guided gut rebuild helps.
- **h1(s):** `Waking Up Tired After 8 Hours? Your Sleep Isn't Telling You`
- **canonical:** `https://empowerx3.com/education/wake-up-tired-after-8-hours/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/why-am-i-bloated-every-afternoon
- HTTP 200 · 921 body words
- **title:** Why Am I Bloated Every Afternoon?
- **meta description:** Wake up fine, bloated by dinner? Bloating that builds through the day has causes — meal pacing, low stomach acid, imbalanced gut bacteria.
- **h1(s):** `Why Am I Bloated Every Afternoon?`
- **canonical:** `https://empowerx3.com/education/why-am-i-bloated-every-afternoon/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/why-detox-made-me-feel-worse
- HTTP 200 · 976 body words
- **title:** Why Did My Detox Make Me Feel Worse?
- **meta description:** You started a detox to feel better — and felt worse. Here's why detoxes backfire, how pacing works, and what a safe, lab-guided detox looks like.
- **h1(s):** `Why Did My Detox Make Me Feel Worse?`
- **canonical:** `https://empowerx3.com/education/why-detox-made-me-feel-worse/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/why-do-i-feel-better-when-i-leave-my-house
- HTTP 200 · 958 body words
- **title:** Why Do I Feel Better When I Leave My House?
- **meta description:** Feel better at work or on vacation but worse the moment you get home? Symptoms that follow the building are a clue. Here's what to do first.
- **h1(s):** `Why Do I Feel Better When I Leave My House?`
- **canonical:** `https://empowerx3.com/education/why-do-i-feel-better-when-i-leave-my-house/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/education/why-probiotics-didnt-work
- HTTP 200 · 913 body words
- **title:** You Took Probiotics and Nothing Changed. Here's Why.
- **meta description:** Bought the expensive probiotics, took them faithfully, felt the same. Here's why probiotics alone rarely work — and the order your gut actually needs.
- **h1(s):** `You Took Probiotics and Nothing Changed. Here's Why.`
- **canonical:** `https://empowerx3.com/education/why-probiotics-didnt-work/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/genetic-meal-prep
- HTTP 200 · 1227 body words
- **title:** Genetic Meal Prep & DNA-Based Nutrition | EmpowerX3
- **meta description:** Your genetics and methylation cycle should shape what you eat. EmpowerX3 builds chef-prepared meal plans from your DNA and bloodwork data.
- **h1(s):** `Why Your Genetics — and Your Methylation Cycle — Should Shape What You Eat`
- **canonical:** `https://empowerx3.com/genetic-meal-prep/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Article`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 14 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/gut-rebuild
- HTTP 200 · 705 body words
- **title:** 90-Day Gut Rebuild & Detox | EmpowerX3 Marble Falls, TX
- **meta description:** Tired, bloated and running on caffeine? EmpowerX3's 90-day gut rebuild combines lab work, personal coaching and every product you need. Book a free call.
- **h1(s):** `The 90-Day Gut Rebuild & Detox`
- **canonical:** `https://empowerx3.com/gut-rebuild/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Service`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/mold-recovery
- HTTP 200 · 1127 body words
- **title:** Guided Mold Recovery & Detox | EmpowerX3 Marble Falls, TX
- **meta description:** Dealt with mold at home or work and still don't feel like yourself? Guided mold recovery pairs labs, coaching and a phased detox plan.
- **h1(s):** `Guided Mold Recovery`
- **canonical:** `https://empowerx3.com/mold-recovery/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Service`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/solutions
- HTTP 200 · 800 body words
- **title:** Core Program: Genetic Blueprint & Meal Plan | EmpowerX3
- **meta description:** EmpowerX3's Core Program maps your DNA and blood work, then builds a meal plan from your results. One-time $1,200 Core Analysis. Available nationwide.
- **h1(s):** `Your DNA blueprint, mapped. Your meal plan, built from your results.`
- **canonical:** `https://empowerx3.com/solutions/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `Service`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 3 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/tools
- HTTP 200 · 1382 body words
- **title:** ExoPod, Wolfpack & Genetic Nutrition | EmpowerX3
- **meta description:** EmpowerX3's cellular recovery tools: the ExoPod 10-in-1 recovery pod, Wolfpack Hill Country hiking group, and genetic-based nutrition in Marble Falls.
- **h1(s):** `Cellular Recovery Tools & Programs`
- **canonical:** `https://empowerx3.com/tools/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage`, `FAQPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 7 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/terms
- HTTP 200 · 1027 body words
- **title:** Terms of Service — EmpowerX3
- **meta description:** EmpowerX3 Terms of Service governing the use of our website and services, including medical disclaimer, user conduct, intellectual property, and limitation of liability.
- **robots:** noindex — the page asks search engines not to index it (Confirmed). On-page SEO findings do NOT apply, and it must NOT be added to sitemap.xml or llms.txt.
- **h1(s):** `Terms of Service`
- **canonical:** `https://empowerx3.com/terms/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/privacy
- HTTP 200 · 626 body words
- **title:** Privacy Policy — EmpowerX3
- **meta description:** EmpowerX3 Privacy Policy covering data collection, cookies, comments, media, and your rights regarding personal information.
- **robots:** noindex — the page asks search engines not to index it (Confirmed). On-page SEO findings do NOT apply, and it must NOT be added to sitemap.xml or llms.txt.
- **h1(s):** `Privacy Policy`
- **canonical:** `https://empowerx3.com/privacy/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

## https://empowerx3.com/portal
- HTTP 200 · 11 body words
- **title:** Sign In — EmpowerX3 Portal
- **meta description:** Access your EmpowerX3 client portal.
- **robots:** noindex — the page asks search engines not to index it (Confirmed). On-page SEO findings do NOT apply, and it must NOT be added to sitemap.xml or llms.txt.
- **h1(s):** `Sign In`
- **canonical:** `https://empowerx3.com/portal/login/` (server-rendered)
- **JSON-LD @types present:** _(none — safe to recommend adding schema)_
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 1 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card — verified in the server `<head>`.

## https://empowerx3.com/portal/login
- HTTP 200 · 11 body words
- **title:** Sign In — EmpowerX3 Portal
- **meta description:** Access your EmpowerX3 client portal.
- **robots:** noindex — the page asks search engines not to index it (Confirmed). On-page SEO findings do NOT apply, and it must NOT be added to sitemap.xml or llms.txt.
- **h1(s):** `Sign In`
- **canonical:** `https://empowerx3.com/portal/login/` (server-rendered)
- **JSON-LD @types present:** _(none — safe to recommend adding schema)_
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 1 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card — verified in the server `<head>`.

## https://empowerx3.com/portal/logout
- HTTP 200 · 11 body words
- **title:** Sign In — EmpowerX3 Portal
- **meta description:** Access your EmpowerX3 client portal.
- **robots:** noindex — the page asks search engines not to index it (Confirmed). On-page SEO findings do NOT apply, and it must NOT be added to sitemap.xml or llms.txt.
- **h1(s):** `Sign In`
- **canonical:** `https://empowerx3.com/portal/login/` (server-rendered)
- **JSON-LD @types present:** _(none — safe to recommend adding schema)_
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 1 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card — verified in the server `<head>`.

## https://empowerx3.com/thank-you
- HTTP 200 · 53 body words
- **title:** Message Received — EmpowerX3
- **meta description:** Thanks for reaching out. Gary will be in touch within one business day.
- **robots:** noindex — the page asks search engines not to index it (Confirmed). On-page SEO findings do NOT apply, and it must NOT be added to sitemap.xml or llms.txt.
- **h1(s):** `You're on the Map`
- **canonical:** `https://empowerx3.com/thank-you/` (server-rendered)
- **JSON-LD @types present:** `LocalBusiness`, `HealthAndBeautyBusiness`, `MedicalBusiness`, `WebPage` — **already present; do NOT recommend adding these**
- **Open Graph:** og:type, og:url, og:title, og:description, og:image, og:site_name
- **Twitter:** twitter:card, twitter:title, twitter:description, twitter:image
- **images:** 2 total, all have alt
- **Already present (do NOT recommend adding):** <title>, meta description, canonical, Open Graph tags, Twitter card, JSON-LD schema — verified in the server `<head>`.

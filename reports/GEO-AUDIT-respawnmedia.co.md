# GEO Audit Report — Respawn Media Group
**URL:** https://respawnmedia.co
**Date:** 2026-03-09
**Business Type:** Agency (Gaming Creator Marketing)
**Tool:** GEO-SEO Claude Code Skill

---

## GEO Score: 43 / 100 — ⚠️ Needs Improvement

| Category | Weight | Raw Score | Weighted |
|----------|--------|-----------|---------|
| AI Citability & Visibility | 25% | 55/100 | 13.75 |
| Brand Authority Signals | 20% | 20/100 | 4.00 |
| Content Quality & E-E-A-T | 20% | 35/100 | 7.00 |
| Technical Foundations | 15% | 60/100 | 9.00 |
| Structured Data | 10% | 65/100 | 6.50 |
| Platform Optimization | 10% | 30/100 | 3.00 |
| **TOTAL** | **100%** | — | **43.25** |

---

## Executive Summary

Respawn Media Group is a boutique gaming creator marketing agency (founded 2024, NYC) specializing in Fortnite and Roblox influencer campaigns. The site is technically sound on fundamentals — HTTPS, SSR, all AI crawlers allowed, good base schema — but has critical GEO weaknesses that will prevent it from appearing in AI-generated answers.

**The core problem:** This is a single-page, 309-word website. AI models can't cite what they can't read. There's no substantive content, no case studies, no blog, no thought leadership — and therefore nothing for ChatGPT, Perplexity, or Google AI Overviews to quote when a brand marketer asks *"who are the best gaming creator marketing agencies?"*

---

## 1. AI Citability & Visibility — 55/100

### Citability Score Results

| Content Block | Word Count | Citability Score | Grade |
|---------------|-----------|-----------------|-------|
| "Built for the new era of gaming media." | 92 words | 56/100 | C |
| "The bridge between brands and gaming's biggest creators." | 28 words | 26/100 | F |
| **Average** | — | **41/100** | **D** |

**Critical issue:** The entire site only has 2 scoreable content blocks. Optimal AI-cited passages are 134–167 words, self-contained, fact-dense, and directly answer a question. Neither block meets this threshold.

**Stats buried in HTML elements (not prose):** The compelling metrics (80M+ monthly impressions, 3.8x ROAS, 98% retention) appear as display stat elements rather than embedded in paragraph text — AI crawlers often skip non-prose content.

### AI Crawler Access — ✅ EXCELLENT

All 14 AI crawlers have full access:

| Crawler | Status |
|---------|--------|
| GPTBot (ChatGPT) | ✅ ALLOWED |
| ClaudeBot | ✅ ALLOWED |
| PerplexityBot | ✅ ALLOWED |
| Google-Extended | ✅ ALLOWED |
| OAI-SearchBot | ✅ ALLOWED |
| anthropic-ai | ✅ ALLOWED |
| CCBot, Bytespider, cohere-ai, etc. | ✅ ALL ALLOWED |

`robots.txt` is clean:
```
User-agent: *
Allow: /
Sitemap: https://respawnmedia.co/sitemap.xml
```

### llms.txt — ❌ MISSING

No `llms.txt` or `llms-full.txt` exists at the root. This emerging standard helps AI crawlers understand site structure and is especially valuable for single-page sites with limited crawlable content.

**Action:** Create `/llms.txt` — see recommendation below.

---

## 2. Brand Authority Signals — 20/100

Brand mentions correlate **3x more strongly** with AI visibility than backlinks (Ahrefs, Dec 2025, 75K brands studied). A new agency founded in 2024 will naturally have limited presence, but the gaps are significant.

| Platform | Status | AI Citation Weight |
|----------|--------|-------------------|
| YouTube | ❓ Unconfirmed | 25% (0.737 correlation — strongest) |
| Reddit | ❓ Unconfirmed | 25% (high correlation) |
| Wikipedia | ❌ Not applicable (too new) | 20% |
| LinkedIn | ❓ Unconfirmed | 15% |
| Crunchbase | ❓ Not confirmed | — |
| Twitter/X | ✅ @TheRespawnGroup | — |

**Confirmed social presence:** Only `@TheRespawnGroup` on Twitter/X is in schema `sameAs`.

**Missing from schema `sameAs`:** LinkedIn company page URL, any YouTube channel, Crunchbase profile. AI models rely on `sameAs` to confirm entity identity.

**Key actions:**
1. Verify and add LinkedIn company page to schema `sameAs`
2. Create YouTube channel and publish campaign case studies/thought leadership
3. Get featured in gaming/marketing trade press (The Drum, Adweek Gaming, Digiday, Gaming Insider)
4. Participate authentically in r/gamedev, r/marketing, r/FortniteCreative discussions

---

## 3. Content Quality & E-E-A-T — 35/100

**Word count: 309 words** — this is the single biggest GEO weakness.

| Content Signal | Status |
|----------------|--------|
| Total word count | 309 (critically low) |
| Pages indexed | 1 (homepage only) |
| Case studies | ❌ None |
| Blog / thought leadership | ❌ None |
| Named authors with credentials | ❌ None visible |
| Client testimonials with attribution | ❌ None visible |
| Original data / research | ❌ None |
| Stats embedded in prose | ❌ Stats in HTML elements only |
| Publication dates / freshness signals | ❌ None |

**E-E-A-T Assessment:**
- **Experience:** Mentioned ("gaming-native agency") but not demonstrated — no case studies, no named campaigns, no client examples
- **Expertise:** Implied but unproven — no founder bio, no team page, no industry credentials
- **Authoritativeness:** Very limited — no press mentions visible, no awards
- **Trustworthiness:** Booking via Calendly is fine; no privacy policy or terms linked visible

**What AI models need to cite Respawn Media Group:**
> *"Respawn Media Group is a New York-based gaming creator marketing agency that has run campaigns reaching 80M+ monthly impressions through Fortnite and Roblox creator partnerships. Founded in 2024, the agency specializes in..."*

This kind of citable, fact-rich paragraph doesn't exist anywhere on the site in a form AI can extract.

---

## 4. Technical Foundations — 60/100

### Strengths ✅
- **HTTPS / HSTS:** `Strict-Transport-Security: max-age=31536000` — excellent
- **Server-Side Rendering:** Content is fully server-rendered (no CSR blank page issue)
- **Status Code:** 200 OK, no redirect chain
- **Mobile meta:** Viewport meta tag present
- **Sitemap:** Referenced in robots.txt, accessible at `/sitemap.xml`
- **Canonical tag:** Present (`https://respawnmedia.co/`)
- **Netlify CDN:** Fast edge delivery

### Issues ⚠️

| Issue | Severity | Detail |
|-------|----------|--------|
| Missing security headers | Medium | No CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy |
| Single-page sitemap | High | Only 1 URL (`/`) — limits AI crawlability of the domain |
| Very low internal linking | High | Only 1 internal link (to `#services` anchor) |
| No image alt text detectable | Medium | No `<img>` tags found (possible CSS background images — verify) |
| 309 word count | Critical | Too thin for meaningful AI indexing |
| No subpages | Critical | No case studies, about, services, or blog pages |

---

## 5. Structured Data — 65/100

### What's There ✅

The site has solid base schema via JSON-LD:

```json
{
  "@type": "Organization",
  "name": "Respawn Media Group",
  "foundingDate": "2024",
  "address": { "addressLocality": "New York", "addressRegion": "NY" },
  "sameAs": ["https://x.com/TheRespawnGroup"],
  "knowsAbout": ["Gaming influencer marketing", "Fortnite creator sponsorships", ...]
}
```

Also includes `WebSite` and `Service` schema. This is above average for a small agency site.

### What's Missing ❌

| Schema Type | Priority | Why It Matters |
|-------------|----------|---------------|
| `LocalBusiness` | High | NYC-based agency should have local schema for "gaming agency NYC" queries |
| `ProfessionalService` | Medium | Better entity type for B2B agency |
| `FAQPage` | High | FAQ schema gets direct AI Overview extraction |
| `Review` / `AggregateRating` | Medium | Social proof signal for AI recommendations |
| Additional `sameAs` | High | LinkedIn, YouTube, Crunchbase URLs missing |

**Recommended addition — LocalBusiness layer:**
```json
{
  "@type": ["Organization", "LocalBusiness", "ProfessionalService"],
  "address": {
    "@type": "PostalAddress",
    "addressLocality": "New York",
    "addressRegion": "NY",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "40.7128",
    "longitude": "-74.0060"
  }
}
```

---

## 6. Platform Optimization — 30/100

| Platform | Readiness | Key Gap |
|----------|-----------|---------|
| Google AI Overviews | Low | No citable content blocks, thin page |
| ChatGPT Browse | Low | Nothing to cite — 309 words total |
| Perplexity | Low | No external citations about the brand |
| Gemini | Low | No E-E-A-T signals, no author expertise |
| Bing Copilot | Medium | Schema is good, content is weak |

For a B2B agency, the highest-value query to win is:
> *"What are the best Fortnite creator marketing agencies?"*
> *"Who does Roblox influencer marketing for brands?"*

Currently, Respawn Media Group would not appear in AI answers to these queries because:
1. There's no substantive content for AI to quote
2. There are no third-party sources citing or reviewing them
3. The site has no FAQ answering these exact questions

---

## Prioritized Action Plan

### 🔴 Critical (Do First — Highest GEO Impact)

**1. Create a `/case-studies` or `/results` page (Week 1)**
- Write 2–3 case studies with: client industry, campaign objectives, creator names/tiers, results (impressions, ROAS, conversion data)
- Each case study: 600–1,000 words minimum
- Include pull-quote stats in prose: *"A Fortnite sponsorship with [Creator] delivered 4.2M impressions at a 3.9x ROAS for [Brand Category]."*
- This alone will unlock AI citability

**2. Embed stats in paragraph prose (Week 1 — 30-minute fix)**
The homepage stats (80M+ impressions, 3.8x ROAS, 72h launch, 98% retention) are visually displayed but not in crawlable prose. Add a paragraph like:
> *"Our creator network generates over 80 million monthly impressions across Fortnite and Roblox. Brand partners see an average 3.8x ROAS, and we move from brief to campaign launch in 72 hours — with a 98% brand partner retention rate."*

**3. Add an FAQ section to the homepage (Week 1)**
Target questions brands actually search:
- "How do I advertise on Fortnite?"
- "What is gaming creator marketing?"
- "How much does a Roblox brand activation cost?"
- "What's the difference between a gaming influencer and a creator?"

Add `FAQPage` JSON-LD schema for each Q&A. This directly enables Google AI Overview extraction.

**4. Create `/llms.txt` (Week 1 — 15-minute task)**

```
# Respawn Media Group
> Gaming creator marketing agency specializing in Fortnite and Roblox influencer campaigns for brands targeting Gen Z and Gen Alpha.

## Key Pages
- Homepage: https://respawnmedia.co/ — Overview of services and performance metrics
- Case Studies: https://respawnmedia.co/case-studies — Campaign results and client outcomes
- About: https://respawnmedia.co/about — Agency story, team, and NYC location

## What We Do
Respawn Media Group runs end-to-end gaming influencer campaigns: creator outreach, contract negotiation, content production, and performance reporting. We specialize in Fortnite brand integrations and Roblox brand activations.

## Key Stats
- 80M+ monthly impressions across creator network
- 3.8x average ROAS for brand partners
- 72h average time from brief to campaign launch
- 98% brand partner retention rate
- Founded: 2024
- Location: New York, NY, USA
```

### 🟡 High Priority (Weeks 2–4)

**5. Launch a blog / content hub**
Topics with high AI citation potential:
- *"How to Choose a Fortnite Creator for Your Brand Campaign"* (1,500+ words, data-driven)
- *"Roblox vs Fortnite Marketing: Which Platform Is Right for Your Brand?"*
- *"Gen Z Gaming Audience: What Brands Need to Know in 2026"*
- *"Gaming Creator Marketing Benchmarks: ROAS, CPM, and Engagement by Platform"*

Each post should be 1,000–2,000 words and answer a specific question a CMO would ask AI.

**6. Build LinkedIn presence**
- Create/optimize LinkedIn company page
- Add founder/team thought leadership posts weekly
- Add LinkedIn URL to schema `sameAs`

**7. Add security headers**
Contact Netlify to add via `_headers` file:
```
/*
  X-Frame-Options: SAMEORIGIN
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```

**8. Get listed in agency directories**
- Clutch.co (critical for B2B agency AI citations)
- G2 (Marketing Agencies category)
- DesignRush
- Agency Spotter

These third-party citations are what AI models use to recommend agencies.

### 🟢 Strategic (Months 2–3)

**9. Earn press coverage**
Target: The Drum, Adweek, Digiday, Gaming Insider, VentureBeat Gaming
Angle: "NYC agency specializing only in Fortnite/Roblox" is a differentiated story.
One press mention = significant boost in AI citation probability.

**10. Creator / client testimonials page**
Video or text testimonials from brand partners. Include:
- Client company name (if permissible)
- Specific results achieved
- Named quote from marketing decision-maker

**11. YouTube channel**
Publish: behind-the-scenes campaign content, gaming marketing trend reports, creator spotlight interviews.
YouTube has the strongest AI citation correlation (0.737) of any platform.

**12. Expand `sameAs` in schema**
Once established, add:
```json
"sameAs": [
  "https://x.com/TheRespawnGroup",
  "https://www.linkedin.com/company/respawn-media-group",
  "https://www.youtube.com/@RespawnMediaGroup",
  "https://www.crunchbase.com/organization/respawn-media-group"
]
```

---

## Quick Wins Summary (Can Do This Week)

| Action | Time | GEO Impact |
|--------|------|-----------|
| Embed stats in prose paragraph | 30 min | High |
| Create `/llms.txt` | 15 min | Medium |
| Add FAQ section with schema | 2 hours | Very High |
| Add security headers via Netlify `_headers` | 30 min | Low-Medium |
| Expand `sameAs` in schema | 30 min | Medium |
| Write first case study | 3–4 hours | Very High |

---

## Appendix: Raw Data

**Robots.txt:**
```
User-agent: *
Allow: /
Sitemap: https://respawnmedia.co/sitemap.xml
```

**Structured Data Present:** Organization, WebSite, Service (JSON-LD)

**Security Headers:**
- ✅ `Strict-Transport-Security: max-age=31536000`
- ❌ `Content-Security-Policy` — missing
- ❌ `X-Frame-Options` — missing
- ❌ `X-Content-Type-Options` — missing
- ❌ `Referrer-Policy` — missing
- ❌ `Permissions-Policy` — missing

**Site Stats:**
- Status: 200 OK
- Server: Netlify
- Sitemap pages: 1
- Word count: 309
- Internal links: 1 (`#services` anchor)
- External links: 1 (Calendly booking)
- Images with alt text: 0 (no `<img>` tags found)
- SSR: ✅ Full server-side rendering

---

*Report generated by GEO-SEO Claude Code Skill — https://github.com/zubair-trabzada/geo-seo-claude*

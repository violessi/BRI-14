# Yibby.ai - Full QA Audit Report

**Website:** https://yibby.ai
**Audit Date:** May 12, 2026
**Auditor:** Automated QA Audit (BRI-14)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Site Overview](#site-overview)
3. [UI/UX Audit](#uiux-audit)
4. [SEO Audit](#seo-audit)
5. [Recommendations Summary](#recommendations-summary)

---

## Executive Summary

Yibby.ai is an emotion-driven gift discovery platform that helps users find meaningful gifts for "her" or "him." The site differentiates itself through relationship-based curation and narrative-driven product descriptions rather than traditional e-commerce browsing. The platform curates gifts from partner sellers and guides users via quizzes and emotional categorization.

**Overall Assessment:** The site has a strong brand identity and clear value proposition but suffers from several technical SEO gaps, content inconsistencies, missing trust signals, and incomplete pages that undermine user confidence and search visibility.

| Area | Rating | Summary |
|------|--------|---------|
| UI/UX | 6/10 | Clean design, but loading issues, content bugs, and missing trust elements |
| SEO | 5/10 | Basic foundations present, but critical meta tags and technical SEO elements missing |

---

## Site Overview

### Site Architecture

The site has 7 static pages plus product and blog content:

| Page | URL | Priority |
|------|-----|----------|
| Homepage | `/` | 1.0 |
| Gifts for Her (Landing) | `/gifts-for-her` | 0.9 |
| Gifts for Her (Shop) | `/gifts-for-her/shop` | 0.9 |
| Gifts for Him (Landing) | `/gifts-for-him` | 0.9 |
| Gifts for Him (Shop) | `/gifts-for-him/shop` | 0.9 |
| Gift Finder Quiz | `/quiz` | 0.7 |
| Blog | `/blog` | 0.7 |

### Sitemap Structure

- **Sitemap index** at `/sitemap.xml` references 6 sub-sitemaps: static, products, sellers, blog, collections, and quiz.
- All sitemaps last modified: May 11, 2026.
- `robots.txt` properly configured: allows all crawlers, blocks `/api/`, references sitemap.

### Product Catalog

- **Gifts for Her:** 160 products ($10.99 - $549)
- **Gifts for Him:** 164 products ($29.40 - $1,199.99)
- **Blog:** 15 articles, primarily by Jake Parks

---

## UI/UX Audit

### 1. Homepage

**Strengths:**
- Clean, minimal design with strong emotional messaging
- Clear dual-path hero section (For Her / For Him) with compelling imagery
- Well-structured value proposition section ("Gift-Giving, Reimagined")
- Logical 3-step "How Yibby Works" section
- Good visual hierarchy with strategic whitespace

**Issues:**
- No visible navigation menu or header nav bar beyond the hero CTAs
- No footer visible with legal links, social links, or secondary navigation
- Only two primary CTAs ("Shop All Gifts" and "Gift Guide Quiz") - limited conversion paths
- No trust signals (reviews, testimonials, press mentions, security badges)
- No newsletter signup on homepage
- No cookie consent banner detected

### 2. Category Landing Pages (Gifts for Her / Gifts for Him)

**Strengths:**
- Category organization by interest (Health & Wellness, Hobbies & Activities, Home & Kitchen)
- Smart search feature filtering by personality, interest, occasion, and price
- Multiple entry points (Start Exploring, Shop All Gifts, Gift Guide Quiz)

**Issues:**

| Severity | Issue | Page |
|----------|-------|------|
| Critical | "Gifts for Him" page displays "Thoughtfully Chosen for Her" section - content mismatch from template reuse | `/gifts-for-him` |
| Medium | "Loading options..." placeholder visible - suggests dynamic content may fail to load | `/gifts-for-her` |
| Low | Limited product preview on landing pages - heavy reliance on click-through | Both |

### 3. Shop Pages

**Strengths:**
- Clean product card layout with heart/favorite icons
- Emotional, narrative-driven product descriptions
- Breadcrumb navigation present
- Filter and sort functionality available
- "Trending Now" / "Gifts Under $50" promotional sections

**Issues:**

| Severity | Issue |
|----------|-------|
| Medium | Product descriptions are excessively long (2-3 sentences per card) - slows scanning and browsing |
| Medium | Sale pricing format appears inconsistent (e.g., "$X.XX$Y.YY" concatenated without clear strikethrough) |
| Medium | Filter options are limited and not clearly surfaced |
| Low | Product images not visible in initial page load content - may indicate lazy loading or rendering dependency |
| Low | "You have discovered all 160 gifts!" message shown even when all products load at once - confusing pagination UX |

### 4. Gift Finder Quiz

**Issues:**

| Severity | Issue |
|----------|-------|
| Critical | Quiz page shows "Loading quizzes..." indefinitely - quiz content fails to render |
| Critical | No fallback content or error messaging when quiz fails to load |
| Medium | No visible retry mechanism or alternative path for users |

### 5. Blog

**Strengths:**
- Clean layout with consistent thumbnail imagery
- Featured "Spotlight" sections
- "Stay in the Loop" newsletter signup
- Consistent author attribution (Jake Parks)

**Issues:**
- Multiple posts share identical publication dates (12 of 15 posted on April 30, 2026; 3 older posts from Feb-Apr 2026) - batch publishing reduces perceived freshness
- All content focused on gift guides - limited topic diversity

### 6. Global UX Issues

| Category | Issue | Severity |
|----------|-------|----------|
| Trust | No customer reviews or testimonials anywhere on site | High |
| Trust | No security badges or payment trust signals | High |
| Legal | No visible privacy policy or terms of service links | High |
| Legal | No cookie consent banner | Medium |
| Navigation | No persistent header navigation across pages | Medium |
| Navigation | No visible footer with sitemap links | Medium |
| Social | Only TikTok (@askyibby) linked - no Instagram, Facebook, Pinterest | Low |
| Contact | Contact email (hello@yibby.com) only in schema markup, not visible to users | Medium |
| Search | Search feature exists in schema but not prominently surfaced in UI | Low |

### 7. Accessibility

**Present:**
- Skip-to-main-content link (`#main-content`) on all pages
- Schema.org structured data (Organization, WebSite, BreadcrumbList)
- Some descriptive image alt text

**Missing or Unverified:**
- HTML `lang` attribute not confirmed
- ARIA labels not observed on interactive elements
- Color contrast ratios not verifiable from markup
- Keyboard navigation support unknown
- Screen reader compatibility untested
- Focus management on dynamic content (quiz, filters) unverified

---

## SEO Audit

### 1. Meta Tags

| Page | Title | Meta Description | Status |
|------|-------|-----------------|--------|
| Homepage | "Discover the Perfect Gift \| Yibby" | "Discover meaningful gifts that speak from the heart..." | Present |
| Gifts for Her | "Gifts for Her - Discover the Perfect Gift \| Yibby" | Present | OK |
| Gifts for Her Shop | "Gifts for Her \| Yibby" | "Discover the perfect gift for her..." | OK |
| Gifts for Him | "Gifts for Him - Discover the Perfect Gift \| Yibby" | Present | OK |
| Gifts for Him Shop | "Gifts for Him \| Yibby" | Present | OK |
| Quiz | "Gift Finder Quizzes - Find the Perfect Gift \| Yibby" | "Take our gift finder quizzes..." | OK |
| Blog | Present | Present | OK |

**Issues:**
- Title tags are present but somewhat generic - could be more keyword-rich
- Meta descriptions are present but several are very similar across pages
- No unique selling proposition differentiation in titles

### 2. Technical SEO - Critical Issues

| Issue | Severity | Impact |
|-------|----------|--------|
| **No canonical URL tags detected** | Critical | Duplicate content risk across URL variations |
| **No Twitter Card meta tags** | High | Poor social sharing appearance on Twitter/X |
| **Incomplete Open Graph implementation** | High | Only og:image detected; missing og:title, og:description, og:url, og:type |
| **HTML lang attribute not confirmed** | Medium | Accessibility and language targeting issues |
| **Viewport meta tag not confirmed** | Medium | Mobile rendering may be affected |
| **No favicon link tag in HTML head** | Low | Browser tab appearance (favicon exists at /favicon.png but not linked) |

### 3. Heading Hierarchy

**Homepage:**
- H1: "Discover the Perfect Gift for Her or Him" (1x - correct)
- H2: 6 instances (FOR HER, FOR HIM, Gift-Giving Reimagined, Why Choose Yibby?, How Yibby Works, Ready to Find the Perfect Gift?)
- H3: 7 instances (feature descriptions and process steps)

**Assessment:** Good heading hierarchy on homepage. H1 is unique and descriptive.

### 4. Structured Data (JSON-LD)

**Present on all pages:**
- `Organization` schema (name, URL, logo, description, TikTok sameAs, contactPoint)
- `WebSite` schema with SearchAction
- `BreadcrumbList` schema on shop pages

**Missing:**
- `Product` schema on individual product pages
- `Article` or `BlogPosting` schema on blog posts
- `FAQPage` schema (if applicable)
- `Review` or `AggregateRating` schema

### 5. Image Optimization

| Aspect | Status | Notes |
|--------|--------|-------|
| CDN delivery | Partial | Hero images via Unsplash CDN with optimization params |
| WebP format | Not detected | JPG format used for hero images |
| Lazy loading | Not detected | No `loading="lazy"` attributes observed |
| Width/height attributes | Not confirmed | May cause CLS (Cumulative Layout Shift) |
| Alt text | Partial | Present on some images, missing on others |
| Image compression | Yes | Query params include `q=80` quality setting |

### 6. Internal Linking

**Structure:**
- Homepage links to: `/gifts-for-her/shop`, `/quiz`
- Category pages link to: shop pages, quiz, each other
- Blog posts link to relevant product pages

**Issues:**
- Homepage has very few internal links (only 2-3 primary CTAs)
- No footer navigation with comprehensive internal links
- No sidebar or related content links on blog posts
- "Gifts for Him" section not directly linked from homepage hero (only "For Her" shop link confirmed)

### 7. URL Structure

- Clean, semantic URLs (`/gifts-for-her/shop`, `/quiz`, `/blog`)
- Proper hierarchy (`/gifts-for-her` > `/gifts-for-her/shop`)
- HTTPS enforced across all pages

### 8. Robots & Crawlability

- `robots.txt` properly configured with sitemap reference
- API endpoints correctly blocked (`/api/`)
- Sitemap index with 6 sub-sitemaps well-organized
- All pages recently updated (May 11, 2026)

### 9. Page Speed Indicators

- External image loading from Unsplash CDN (network dependency)
- Dynamic content loading (quiz page, filter options) - JavaScript rendering dependency
- No evidence of preload/prefetch directives for critical resources
- Number of scripts/stylesheets not quantifiable from markup analysis

### 10. Content SEO

**Strengths:**
- Unique, emotionally-driven product descriptions (not generic manufacturer copy)
- Blog content targeting gift-related long-tail keywords
- Clear topical authority in gift discovery niche

**Weaknesses:**
- Product descriptions prioritize emotion over keyword optimization
- No visible user-generated content (reviews, ratings)
- Limited keyword variety in page titles
- Blog posts batch-published (less organic publishing cadence)

---

## Recommendations Summary

### Critical (Fix Immediately)

1. **Fix the "Gifts for Him" content mismatch** - The page shows "Thoughtfully Chosen for Her" content instead of him-specific recommendations
2. **Fix the Quiz page** - Currently broken with perpetual "Loading quizzes..." state and no fallback
3. **Add canonical URL tags** to all pages to prevent duplicate content issues
4. **Add privacy policy and terms of service** - Legal requirement for most jurisdictions
5. **Add cookie consent banner** - Required for GDPR/CCPA compliance

### High Priority

6. **Complete Open Graph implementation** - Add og:title, og:description, og:url, og:type to all pages
7. **Add Twitter Card meta tags** - Improve social sharing on Twitter/X
8. **Add customer reviews/testimonials** - Critical trust signal missing entirely
9. **Add visible contact information** - Email currently only in schema markup
10. **Build out footer navigation** - Include legal links, social media, secondary nav, contact info

### Medium Priority

11. **Verify and add HTML lang attribute** (`lang="en"`)
12. **Verify and add viewport meta tag** for mobile responsiveness
13. **Add Product schema** (JSON-LD) to product pages for rich search results
14. **Add Article/BlogPosting schema** to blog posts
15. **Implement lazy loading** on images (`loading="lazy"`)
16. **Convert images to WebP format** for better performance
17. **Improve internal linking** - Add more cross-links between pages, related products, related blog posts
18. **Shorten product card descriptions** on shop pages for faster scanning
19. **Improve filter UX** on shop pages with more visible and descriptive filter options
20. **Add persistent header navigation** across all pages

### Low Priority

21. **Diversify social media presence** beyond TikTok
22. **Stagger blog publication dates** for more organic appearance
23. **Add breadcrumbs to all pages** (currently only on shop pages)
24. **Add preload directives** for critical CSS/fonts
25. **Implement image width/height attributes** to prevent CLS
26. **Add newsletter signup to homepage**
27. **Surface search functionality** more prominently in UI

---

*Report generated for Linear ticket BRI-14. Audit based on live site analysis performed May 12, 2026.*

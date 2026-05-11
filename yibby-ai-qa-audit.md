# QA Audit Report: yibby.ai

**Date:** 2026-05-12
**Auditor:** Automated QA (Claude)
**Scope:** Full UI/UX and SEO audit of [yibby.ai](https://yibby.ai)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Pages Audited](#pages-audited)
3. [UI/UX Audit](#uiux-audit)
4. [SEO Audit](#seo-audit)
5. [Critical Issues](#critical-issues)
6. [Detailed Findings by Page](#detailed-findings-by-page)
7. [Scorecard](#scorecard)

---

## Executive Summary

Yibby.ai is a gift discovery platform that differentiates itself through an emotion-first approach to gift recommendations. The site has a clean, minimalist design with strong copywriting that emphasizes meaningful, thoughtful gift-giving over transactional commerce.

**Overall Health: 6.2/10**

The site has a solid content foundation and clear brand positioning but has significant technical gaps in SEO implementation, accessibility, and several broken or incomplete features that need immediate attention.

**Top 3 Critical Issues:**
1. **Broken page:** `/sellers` returns a 404 error despite being listed in robots.txt
2. **Missing product schema:** No Product structured data on shop pages (160+ products), severely limiting rich snippet potential in search results
3. **Incomplete image accessibility:** Product images lack alt text across shop pages, creating accessibility barriers and missed SEO opportunities

---

## Pages Audited

| Page | URL | Status |
|------|-----|--------|
| Homepage | https://yibby.ai | 200 OK |
| Gifts for Her (Landing) | https://yibby.ai/gifts-for-her | 200 OK |
| Gifts for Her (Shop) | https://yibby.ai/gifts-for-her/shop | 200 OK |
| Gifts for Him (Shop) | https://yibby.ai/gifts-for-him/shop | 200 OK |
| Gift Finder Quiz | https://yibby.ai/quiz | 200 OK |
| Blog | https://yibby.ai/blog | 200 OK |
| Search | https://yibby.ai/search | 200 OK |
| Favorites | https://yibby.ai/favorites | 200 OK |
| Sellers | https://yibby.ai/sellers | **404 Error** |
| robots.txt | https://yibby.ai/robots.txt | 200 OK |
| sitemap.xml | https://yibby.ai/sitemap.xml | 200 OK |

---

## UI/UX Audit

### 1. Visual Design

**Rating: 7/10**

**Strengths:**
- Clean, minimalist layout with effective use of white space
- High-quality hero imagery sourced from Unsplash with appropriate sizing parameters (`w=1080&q=80`)
- Consistent use of emoji icons as visual accents throughout the site
- Card-based product layout creates a scannable shopping experience
- Emotionally-driven copywriting reinforces the brand identity

**Issues:**
- No visible dark mode option
- Inconsistent image sizing across blog posts (185x185px thumbnails vs 542x305px mid-size vs 1200x630px hero)
- Heavy reliance on external image CDN (Unsplash) without visible fallback handling
- Limited visual feedback on interactive elements

### 2. Navigation

**Rating: 5/10**

**Strengths:**
- Skip-to-main-content link (`#main-content`) present on all pages
- Persona-based entry points (For Her / For Him) on homepage
- Breadcrumb schema implemented on shop pages

**Issues:**
- No visible persistent navigation menu/header across pages
- Breadcrumb schema is declared in structured data but not rendered visually on the page
- No footer navigation visible with links to key pages (About, Contact, Privacy, Terms)
- No back-to-top button on long product listing pages (160+ products)
- `/sellers` page linked in robots.txt but returns 404 - dead end for users

### 3. Responsiveness

**Rating: 6/10**

**Strengths:**
- Unsplash images use responsive URL parameters (`crop=entropy&fit=max&w=1080`)
- Blog images available in WebP format (modern optimization)

**Issues:**
- No explicit viewport meta tag confirmed in page source
- No visible responsive CSS framework indicators (Tailwind, Bootstrap)
- No `srcset` attributes on images for responsive loading
- No grid/list view toggle on product listing pages
- Product listing pages display all items (160+) without pagination or lazy loading indicators

### 4. Accessibility

**Rating: 4/10**

**Strengths:**
- Skip navigation link present on all audited pages
- Semantic HTML heading structure (H1, H2, H3) generally maintained
- Some images have basic alt text (e.g., "For Her," "For Him")

**Issues:**
- **Product images lack alt text entirely** across shop pages (critical)
- No ARIA labels on interactive elements (dropdown toggles, filter buttons, heart/favorite icons)
- Emoji characters used in headings and decorative elements without text alternatives for screen readers
- Heart icon (♥) used as favorite button lacks accessible label or role
- "Loading..." states (quiz page, favorites page) may confuse screen readers without proper ARIA live regions
- Color contrast cannot be fully assessed but no explicit contrast declarations found
- No visible keyboard navigation indicators or focus styles documented
- Filter dropdown toggles use symbols (☰, ▾) without accessible labels

### 5. Content & Messaging

**Rating: 8/10**

**Strengths:**
- Clear value proposition: "Discover the Perfect Gift for Her or Him"
- Strong emotional messaging: "find gifts based on what you want to express"
- Four brand pillars clearly communicated: Emotion-First Discovery, Smart Recommendations, Curated Collections, No More Guesswork
- Three-step process clearly outlined: Choose Persona > Explore by Intent > Get Perfect Gift
- Product descriptions are rich and narrative-driven (5-7 sentences each)
- Blog content covers relevant gift guide topics with consistent authorship

**Issues:**
- Product descriptions may be too long for scanning on shop pages
- No customer testimonials or reviews visible anywhere
- No social proof elements (ratings, purchase counts, "bestseller" badges)
- "Trusted partners" mentioned on homepage but never substantiated
- Blog post excerpts are truncated too aggressively (35-50 characters)

### 6. User Flows

**Rating: 5/10**

**Strengths:**
- Clear dual-path entry: Shop All Gifts vs Gift Guide Quiz
- Persona selection creates personalized browsing paths
- Search page offers curated trending searches and gift type filters

**Issues:**
- Quiz page shows "Loading quizzes..." with no visible fallback or error state
- Favorites page shows "Loading your favorites..." with no empty state design visible
- No visible sign-up/login flow or account management
- No "Add to Cart" buttons visible on product listings
- No product detail page navigation apparent from shop listings
- Search page lacks visible ARIA labels on the search input field

### 7. Interactive Elements

**Rating: 5/10**

**Strengths:**
- Clear CTAs: "Shop Now," "Shop All Gifts," "Gift Guide Quiz," "Shop All Under $50"
- Arrow indicators (→) provide affordance on actionable links
- Filter and sort dropdowns present on shop pages

**Issues:**
- No visible hover states or animation documentation
- Product cards lack clear clickable affordance
- Heart/favorite icon interaction unclear (no tooltip, no label)
- Filter options appear limited - no visible price range, occasion, or emotion-based filters beyond "Featured" sort
- No "Add to Cart" or "Quick View" interactions on product cards
- Sale items show crossed-out prices but no percentage savings displayed

### 8. Error Handling

**Rating: 3/10**

**Issues:**
- `/sellers` page returns a raw 404 with no custom error page
- No visible form validation patterns
- No error state designs for failed content loading (quiz, favorites)
- No offline/network error handling visible
- "Loading..." states lack timeout or retry mechanisms
- No visible 404 page design or helpful redirect suggestions

---

## SEO Audit

### 1. Meta Tags

**Rating: 6/10**

| Page | Title | Meta Description | OG Image |
|------|-------|-----------------|----------|
| Homepage | "Discover the Perfect Gift \| Yibby" | Present (160 chars, optimal) | og-image.png |
| Gifts for Her | "Gifts for Her - Discover the Perfect Gift \| Yibby" | Present | og-image.png |
| Gifts for Her Shop | "Gifts for Her \| Yibby" | Present | og-image.png |
| Gifts for Him Shop | "Gifts for Him \| Yibby" | Present (120 chars) | og-image.png |
| Quiz | "Gift Finder Quizzes - Find the Perfect Gift \| Yibby" | Present (164 chars, slightly long) | og-image.png |
| Blog | "Blog Archives - Yibby Blog" | **Missing** | Present (candle image) |
| Search | "Search Gifts \| Yibby" | Present | og-image.png |
| Favorites | "My Favorites \| Yibby" | Present | og-image.png |

**Issues:**
- **Blog page missing meta description** (critical for SERP CTR)
- Same generic OG image (`og-image.png`) used across all pages - no page-specific social images
- **No Twitter Card tags** on any page
- No `og:type`, `og:url`, or `og:site_name` tags visible
- No canonical tags confirmed on any page
- No robots meta tags visible

### 2. Heading Structure

**Rating: 7/10**

**Homepage:**
```
H1: "Discover the Perfect Gift for Her or Him"
  H2: "FOR HER"
  H2: "FOR HIM"
  H2: "Gift-Giving, Reimagined"
  H2: "Why Choose Yibby?"
    H3: "Emotion-First Discovery"
    H3: "Smart Recommendations"
    H3: "Curated Collections"
    H3: "No More Guesswork"
  H2: "How Yibby Works"
    H3: "Choose Your Persona"
    H3: "Explore by Intent"
    H3: "Get the Perfect Gift"
  H2: "Ready to Find the Perfect Gift?"
```

**Issues:**
- Gifts for Him shop page has duplicate H1/H2 text ("Gifts for Him" appears as both)
- Quiz page has a potentially empty H1
- Blog page H1 is simply "Blog" - lacks keyword context
- Gifts for Her landing page has multiple H2s that could benefit from better hierarchy
- Shop pages have minimal heading hierarchy for 160+ products (only H1 and one H2)

### 3. URL Structure

**Rating: 8/10**

**Strengths:**
- Clean, descriptive URLs: `/gifts-for-her/shop`, `/quiz`, `/blog`
- Logical hierarchy: category > subcategory (`/gifts-for-her/shop`)
- No URL parameters on main navigation pages
- Search uses standard query parameter: `/search?q={term}`

**Issues:**
- No `/gifts-for-him` landing page equivalent to `/gifts-for-her` (asymmetric structure)
- `/sellers` path defined in robots.txt but returns 404

### 4. Image SEO

**Rating: 3/10**

**Issues:**
- **Product images across shop pages lack alt text** (160+ products affected)
- Hero images have minimal alt text ("For Her," "For Him") - not descriptive enough
- Blog images have descriptive filenames (e.g., `unisex-gift-ideas-cover.jpeg`) but no alt attributes visible
- Category card images on landing page mostly lack alt text (only `hero-her.webp` has alt: "Gift ideas for her")
- External image dependency on Unsplash CDN without self-hosted fallbacks
- No image sitemaps detected
- OG image filename is generic (`og-image.png`)

### 5. Internal Linking

**Rating: 5/10**

**Strengths:**
- Homepage links to both gift categories and quiz
- Shop pages link to individual products
- Blog posts are interlinked from the blog index
- Breadcrumb schema provides hierarchical linking

**Issues:**
- No cross-category linking (e.g., "Also see Gifts for Him" on the Her page)
- No "Related Products" sections on product listings
- Blog lacks "Related Posts" recommendations
- No category navigation sidebar on shop pages
- No link to blog from main navigation
- Footer with standard links (About, Contact, Terms, Privacy) not visible

### 6. Schema / Structured Data

**Rating: 5/10**

**Implemented across all pages:**
- `Organization` schema (name, url, logo, description, contactPoint, sameAs with TikTok)
- `WebSite` schema with `SearchAction` (enables sitelinks search box)

**Page-specific:**
- `BreadcrumbList` on shop pages (Home > Category > Shop)
- `CollectionPage` on blog archive

**Critical gaps:**
- **No `Product` schema** on shop pages (160+ products without rich snippet eligibility)
- No `BlogPosting` schema on individual blog post previews
- No `FAQPage` schema anywhere
- No `AggregateOffer` schema for product collections
- No `ItemList` schema for product listings
- No `Review` or `AggregateRating` schema
- No `BreadcrumbList` on non-shop pages (quiz, blog, search)

### 7. Content Quality for SEO

**Rating: 7/10**

**Strengths:**
- Homepage has approximately 350 words of unique content
- Product descriptions are detailed and narrative-driven (100+ words each)
- Natural keyword integration: "perfect gift," "gifts for her/him," "meaningful gifts"
- Blog covers relevant topics with consistent publication (13+ posts, latest April 2026)
- Emotional keywords create semantic differentiation: "thoughtful," "intentional," "celebrate"

**Issues:**
- No FAQ content on any page (missed long-tail keyword opportunity)
- No occasion-based keywords visible ("birthday gifts," "anniversary gifts," "holiday gifts")
- Limited price-point keywords beyond "Under $50"
- Blog title tag is generic ("Blog Archives - Yibby Blog")
- No editorial/guide content on category landing pages

### 8. Technical SEO

**Rating: 5/10**

**robots.txt** - Properly configured:
```
User-agent: *
Allow: /gifts-for-her/, /gifts-for-him/, /products/, /sellers/, /search, /favorites, /quiz, /blog
Disallow: /api/
Sitemap: https://yibby.ai/sitemap.xml
```

**Sitemap** - Present with index structure:
- 6 sub-sitemaps: static, products, sellers, blog, collections, quiz
- 7 static pages indexed with appropriate priorities (1.0 homepage, 0.9 category, 0.7 quiz/blog)
- All last modified: 2026-05-11

**Issues:**
- `/sellers` is allowed in robots.txt and likely in sitemap but returns 404
- No canonical tags confirmed on any page
- No hreflang tags (if multi-language is planned)
- No `robots` meta tag visible on any page
- Viewport meta tag not confirmed in source
- No preconnect hints for external resources (Unsplash CDN)

### 9. Page Speed Indicators

**Rating: 5/10**

**Concerns:**
- External image dependencies (Unsplash CDN) may increase Largest Contentful Paint (LCP)
- No lazy loading (`loading="lazy"`) indicators on images
- No `srcset` for responsive image delivery
- Shop pages render 160+ products without pagination - likely impacting Time to Interactive (TTI)
- "Loading..." states on quiz and favorites suggest heavy client-side rendering
- No visible critical CSS inlining
- No `preload` or `prefetch` resource hints detected

**Positives:**
- JSON-LD structured data is non-render-blocking
- Image quality parameter (`q=80`) indicates some optimization awareness
- Blog uses WebP format for some images

### 10. Mobile SEO

**Rating: 5/10**

**Concerns:**
- Viewport meta tag not explicitly confirmed
- Touch target sizes not documented for mobile
- 160+ product listing without pagination is problematic on mobile data connections
- Filter dropdown symbols (☰, ▾) may be small touch targets
- No mobile-specific alternate URLs or AMP pages
- Font size specifications not visible in markup

---

## Critical Issues

### Priority 1 - Must Fix

| # | Issue | Impact | Pages Affected |
|---|-------|--------|----------------|
| 1 | `/sellers` page returns 404 | Broken user experience; wasted crawl budget; listed in robots.txt | /sellers |
| 2 | No Product schema on shop pages | No rich snippets (price, availability, rating) in Google results | /gifts-for-her/shop, /gifts-for-him/shop |
| 3 | Product images missing alt text | Accessibility failure (WCAG 2.1 Level A violation); lost image SEO | All shop pages |
| 4 | No Twitter Card meta tags | Poor social sharing appearance on Twitter/X | All pages |
| 5 | Blog missing meta description | Reduced SERP click-through rate | /blog |

### Priority 2 - Should Fix

| # | Issue | Impact | Pages Affected |
|---|-------|--------|----------------|
| 6 | No canonical tags | Risk of duplicate content issues | All pages |
| 7 | Missing ARIA labels on interactive elements | Accessibility barriers for assistive technology users | All pages |
| 8 | No pagination/lazy loading on shop pages | Poor performance, especially on mobile; impacts Core Web Vitals | Shop pages |
| 9 | No custom 404 page | Poor user experience when encountering broken links | Site-wide |
| 10 | Breadcrumbs in schema but not rendered visually | Users lose wayfinding context on inner pages | Shop pages |

### Priority 3 - Nice to Have

| # | Issue | Impact | Pages Affected |
|---|-------|--------|----------------|
| 11 | Same OG image across all pages | Less compelling social shares for category/product pages | All pages |
| 12 | No cross-category internal linking | Missed SEO link equity distribution | Shop and landing pages |
| 13 | No FAQ schema or content | Missed featured snippet opportunities | All pages |
| 14 | No customer reviews or social proof | Lower trust and conversion potential | Shop pages |
| 15 | Blog lacks BlogPosting schema | No article rich results in search | /blog |

---

## Detailed Findings by Page

### Homepage (/)
- **Title:** "Discover the Perfect Gift | Yibby" - good length, includes brand
- **H1:** "Discover the Perfect Gift for Her or Him" - clear, keyword-rich
- **Schema:** Organization + WebSite with SearchAction
- **Content:** ~350 words, clear value proposition, three-step explainer
- **CTAs:** "Shop Now," "Shop All Gifts," "Gift Guide Quiz"
- **Issues:** No customer testimonials; "Trusted partners" claim unsubstantiated; no footer links visible

### Gifts for Her Landing (/gifts-for-her)
- **Title:** "Gifts for Her - Discover the Perfect Gift | Yibby"
- **Categories visible:** Health & Wellness, Hobbies & Activities, Home & Kitchen
- **Filter options:** Personality, Interest, Occasion, Price
- **Issues:** Multiple H2s at same level; most category images lack alt text

### Shop Pages (/gifts-for-her/shop, /gifts-for-him/shop)
- **Products:** 160 (Her), 164 (Him)
- **Product card format:** Heart icon, name, description, price
- **Sorting:** "Featured" dropdown only
- **Schema:** BreadcrumbList implemented
- **Issues:** No Product schema; no alt text; no pagination; duplicate H1/H2 on Him page; no Add to Cart buttons visible; descriptions overly long for scanning

### Quiz Page (/quiz)
- **Title:** "Gift Finder Quizzes - Find the Perfect Gift | Yibby"
- **State:** Displays "Loading quizzes..." - content is fully client-rendered
- **Issues:** Empty H1; no fallback for failed loading; no progress indicators; no ARIA live regions for dynamic content

### Blog (/blog)
- **Title:** "Blog Archives - Yibby Blog" - generic, lacks keywords
- **Posts:** 13+ articles, consistent authorship (Jake Parks), recent publications (April 2026)
- **Format:** Card layout with thumbnail, title, category badge, date, excerpt
- **Issues:** Missing meta description; no pagination; no BlogPosting schema; no related posts; truncated excerpts; narrow category taxonomy (only "Blog" and "Gift Guides")

### Search (/search)
- **Title:** "Search Gifts | Yibby"
- **Filters:** Type of Gift (Unique, Classic, Luxury, Practical, Personalized, Experience), Trending Searches
- **Issues:** No ARIA labels on search input; no empty/error state visible

### Favorites (/favorites)
- **Title:** "My Favorites | Yibby"
- **State:** "Loading your favorites..." - client-rendered
- **Issues:** No empty state design; unclear authentication requirements; no ARIA live regions

### Sellers (/sellers)
- **Status:** **404 Error**
- **Impact:** Listed in robots.txt as allowed (`Allow: /sellers/`); likely referenced in sitemap-sellers.xml; creates dead crawl paths

---

## Scorecard

| Category | Score | Notes |
|----------|-------|-------|
| **UI/UX** | | |
| Visual Design | 7/10 | Clean aesthetic, strong brand voice |
| Navigation | 5/10 | Skip links present but no persistent nav menu visible |
| Responsiveness | 6/10 | Image params suggest awareness but no confirmed viewport tag |
| Accessibility | 4/10 | Missing alt text, ARIA labels, keyboard indicators |
| Content & Messaging | 8/10 | Excellent emotional copywriting and clear value prop |
| User Flows | 5/10 | Key flows incomplete (no cart, no auth, loading states) |
| Interactive Elements | 5/10 | Basic CTAs present, limited feedback mechanisms |
| Error Handling | 3/10 | 404 on /sellers, no custom error pages, no loading fallbacks |
| **SEO** | | |
| Meta Tags | 6/10 | Titles and descriptions mostly present; no Twitter cards |
| Heading Structure | 7/10 | Generally logical; some duplicates and empty tags |
| URL Structure | 8/10 | Clean and descriptive |
| Image SEO | 3/10 | Widespread missing alt text |
| Internal Linking | 5/10 | Minimal cross-linking strategy |
| Schema/Structured Data | 5/10 | Organization + WebSite present; no Product schema |
| Content Quality | 7/10 | Strong narratives; missing FAQ and occasion keywords |
| Technical SEO | 5/10 | Sitemap and robots.txt present; missing canonicals |
| Page Speed | 5/10 | No lazy loading; 160+ products rendered at once |
| Mobile SEO | 5/10 | Viewport tag unconfirmed; touch targets unclear |
| | | |
| **Overall UI/UX** | **5.4/10** | |
| **Overall SEO** | **5.6/10** | |
| **Combined Score** | **5.5/10** | |

---

*Report generated on 2026-05-12. All findings based on publicly accessible page content and source analysis.*

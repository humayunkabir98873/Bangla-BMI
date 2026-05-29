# Technical SEO — Bangla BMI

## Site Structure

```
/                    → Homepage (tool grid)
├── bmi/             → BMI Calculator
├── calorie/         → Calorie + BMR Calculator
├── water/           → Water Intake Calculator
├── ideal-weight/    → Ideal Weight Calculator
├── diet-plan/       → Diet Plan Creator
├── exercise-guide/  → Exercise Guide
├── blog/            → Blog listing
│   ├── post.html   → Blog post template
│   └── posts/      → Blog post content & manifests
├── assets/          → Shared CSS/JS
├── sitemap.xml      → XML sitemap
└── robots.txt       → Robots exclusion
```

## URLs
- Clean, lowercase, hyphen-separated paths
- No query strings for static pages
- Trailing slashes for directories (`/bmi/` not `/bmi`)
- Blog posts: `/blog/post.html?slug=asian-bmi` (query param — acceptable for dynamic loading)

## Sitemap
- Located at `/sitemap.xml`
- Includes all tool pages + blog listing + blog post pages
- Updated when new pages added

## Robots.txt
- Located at `/robots.txt`
- Allows all crawlers
- Points to sitemap

## Performance Targets
- First Contentful Paint: < 1.5s
- Largest Contentful Paint: < 2.5s
- Cumulative Layout Shift: < 0.1
- First Input Delay: < 100ms

## Current Performance Profile
- Zero-build static site (CDN-only Tailwind)
- Google Fonts (Hind Siliguri + Inter) — preconnect in place
- marked.js loaded from CDN (deferred)
- Material Symbols from Google Fonts

## Indexing Strategy
- Prime pages: Homepage, BMI, Calorie, Diet Plan, Exercise Guide
- Blog posts: Index all 6 immediately
- Future: FAQ schema on blog posts for rich results

## Google Search Console Setup
- Property: banglabmi.com (or current domain)
- Sitemap submitted
- robots.txt verified
- Mobile usability checked

## Hreflang
No hreflang needed — site is Bengali-only for Bangladesh audience.

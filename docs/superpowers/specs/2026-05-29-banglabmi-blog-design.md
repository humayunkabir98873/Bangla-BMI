# Bangla BMI Blog — Design Spec

## Overview
Add a Bengali-language health blog section to the Bangla BMI site. Blog posts are written as Markdown files and rendered client-side via marked.js, matching the zero-build-tool architecture of the existing site.

## Architecture

```
blog/
├── index.html            # Listing page — card grid with category filter
├── post.html             # Single post view — reads ?slug= param
├── posts/
│   ├── posts.json        # Manifest — all post metadata
│   ├── asian-bmi.md
│   ├── daily-calorie.md
│   ├── water-intake.md
│   ├── ideal-weight.md
│   ├── diabetes-risk.md
│   └── bp-basics.md
```

### Data Flow
- **posts.json**: Array of `{slug, title, date, excerpt, category, readTime, icon}`
- **.md files**: Pure Markdown content (no frontmatter), starts with `# Title`
- **Listing page**: Fetches `posts.json` on load → renders filtered/sorted card grid
- **Post page**: Reads `?slug=` param → fetches `.md` file + `posts.json` → renders via marked.js → sets dynamic meta tags
- **Library**: marked.js loaded from CDN with `async defer`

### 6 Initial Posts
| # | Slug | Title (bn) | Category |
|---|---|---|---|
| 1 | asian-bmi | এশিয়ান বিএমআই স্ট্যান্ডার্ড | বিএমআই |
| 2 | daily-calorie | দৈনিক ক্যালরি চাহিদা | পুষ্টি |
| 3 | water-intake | সঠিকভাবে পানি পান | সাধারণ স্বাস্থ্য |
| 4 | ideal-weight | আদর্শ ওজন গাইড | বিএমআই |
| 5 | diabetes-risk | ডায়াবেটিস সচেতনতা | সাধারণ স্বাস্থ্য |
| 6 | bp-basics | রক্তচাপ বোঝার উপায় | সাধারণ স্বাস্থ্য |

## Listing Page (`blog/index.html`)
- Blog header with title + subtitle
- Category filter tabs: সবগুলো, বিএমআই, পুষ্টি, সাধারণ স্বাস্থ্য
- 2-column card grid (1-col mobile), each card: icon, category badge, title, excerpt, date + read time
- "Load More" button (starts showing 6, shows all on click — for future scaling)
- Nav link "ব্লগ" added to header nav (between ওজন and existing right items)

## Post Page (`blog/post.html`)
- Breadcrumb: ব্লগ → {category} → {title}
- Article container (max 800px, centered)
- Auto-generated table of contents from `<h2>` headings
- Typography: proper spacing for headings, tables, blockquotes, code, lists
- Sidebar (desktop only): recent 3 posts + category links
- "Related Tools" section at bottom — maps post categories to calculator pages
- Back to blog link

## SEO System
- **Dynamic meta**: Each post sets `<title>`, `<meta description>`, OG:title, OG:description, OG:url, `<link rel="canonical">` via JS
- **JSON-LD**: `Article` schema on post pages (headline, datePublished, author "বাংলা বিএমআই", description, url, publisher)
- **Semantic HTML**: `<article>`, `<time>`, `<nav>`, proper h1/h2 hierarchy
- **Internal links**: "Related Tools" section linking to calculators; posts cross-link to each other
- **Sitemap**: `blog/sitemap.xml` listing all post URLs

## Navigation Updates
- Header nav (desktop & mobile): add "ব্লগ" link
- Footer tools section: add "ব্লগ" link
- Each tool page nav: add "ব্লগ" link

## Content Management
- Adding a post: create `.md` in `blog/posts/`, add entry to `posts.json`, add to `sitemap.xml`
- No build step required — changes take effect immediately on page reload

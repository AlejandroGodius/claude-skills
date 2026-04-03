---
name: seo-check
description: Run SEO audit on current project checking schema, sitemap, meta tags, and Lighthouse
argument-hint: "[url]"
user-invocable: true
allowed-tools: "Bash, Read, Glob, Grep, WebFetch, Agent"
---

# SEO Quick Audit

## Check these in order:

### 1. Schema Markup
- Read `src/app/layout.tsx` and page files for JSON-LD
- Verify LocalBusiness (not just Person) for service businesses
- Check AggregateRating, FAQPage, BreadcrumbList exist

### 2. Meta Tags
- Every page must have unique title (max 60 chars) and description (max 155 chars)
- Check for canonical URLs
- Check for OG images

### 3. Sitemap
- Read `src/app/sitemap.ts` or `public/sitemap.xml`
- Count total URLs
- Verify all important pages are included

### 4. Technical
- Check robots.txt exists and allows indexing
- Check for hreflang tags if multi-language
- Check images use next/image (not raw img)
- Check for alt text on images

### 5. Internal Linking
- Each blog post should link to 2-3 service pages
- Each service page should link to 2-3 blog posts

## Output Format
Report as a checklist with pass/fail for each item. End with top 3 priority fixes.

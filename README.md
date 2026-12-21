# Dink Gear Guide

## Local Development

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

The static export is written to:

```text
out/
```

## Product Data

Edit products in:

```text
src/data/products.ts
```

Add approved, verified affiliate URLs and their networks to `affiliateBySlug`. Leave the entry absent while no retailer link is available; the editorial guidance stays visible.

## Images

Placeholder product images live in:

```text
public/images/products/
```

Use owner-provided or properly licensed replacement images.

## SEO Setup

- The sitemap is generated at `public/sitemap.xml` before build.
- The live sitemap should be available at `https://dinkgearguide.com/sitemap.xml`.
- The live robots file should be available at `https://dinkgearguide.com/robots.txt`.
- Submit the sitemap in Google Search Console after deployment.
- Only curated product pages with substantive guidance should be indexed and appear in the sitemap, regardless of affiliate availability.
- Affiliate links should use `rel="sponsored nofollow noopener noreferrer"`.
- Do not use fake reviews, fake ratings, or fake pricing schema.

## Linkable Assets And Outreach

- `/pickleball-gear-checklist-printable/` is the main shareable asset for new players.
- `/pickleball-club-beginner-gear-handout/` is designed for clubs, instructors, and rec centers.
- `/resources/` is the beginner resource hub.
- These pages should be pitched to clubs and beginner communities, not spammed.
- Keep the pages helpful and lightly commercial.
- Update the last-reviewed date periodically.

## Deployment

GitHub Pages deployment is handled by:

```text
.github/workflows/deploy.yml
```

Repository settings:

- Pages source: GitHub Actions
- Custom domain: `dinkgearguide.com`
- Enable HTTPS once available

DNS:

- Apex domain: GitHub Pages A records
- `www`: CNAME to `YOUR-GITHUB-USERNAME.github.io`

## Launch Checklist

- Add approved affiliate links when available
- Review legal pages
- Replace placeholder images
- Configure GitHub Pages source
- Configure custom domain
- Verify HTTPS
- Test navigation
- Test product pages
- Test mobile layout
- Test affiliate buttons

# Design

## Context

Empty project folder; no existing code. Business is delivery-only, so the site must not imply a storefront. See proposal.md for motivation.

## Goals / Non-Goals

**Goals:**
- Zero-cost, zero-build static page that can be moved to a custom domain later.
- Strong on-page and structured-data local SEO.

**Non-Goals:**
- Ordering backend, CMS, analytics, custom domain, social profiles.

## Decisions

- **Plain HTML + one CSS file, no framework.** Fastest load, nothing to maintain. Alternatives (Astro/Next) add a build step for no benefit on one page.
- **Host on GitHub Pages** (free, `https://<user>.github.io/mucize-tost/`), using `gh` if authenticated. Alternatives: Cloudflare Pages / Vercel free tier; use one of them if `gh` is not logged in.
- **Menu and website link both point to the same URL**, menu uses `#menu`; avoids maintaining two pages.
- **No prices, no photos placeholder claims**: only facts the owner confirmed; prices added later by editing one section.
- **JSON-LD `Restaurant` with `areaServed` and no `address`** to match the service-area-only profile.

## Risks / Trade-offs

- [github.io subdomain carries less brand weight] → move to a custom domain later; keep canonical URL in one place.
- [Google may treat a thin site as low value] → include real descriptive copy per section and the neighbourhood list.
- [Hours 23:00–08:00 wrap past midnight in structured data] → encode as opens 23:00, closes 08:00 per day.

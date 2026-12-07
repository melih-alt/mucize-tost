# Proposal

## Why

The Google Business Profile for MUCİZE TOST has no website, menu link, or social profile. These are core local-SEO signals and block the profile's "Menu" and "Website" buttons. The shop is delivery-only (service-area business, no storefront), so a web page is its main owned presence.

## What Changes

- Add a free, static, single-page Turkish website for MUCİZE TOST (Odunpazarı, Eskişehir).
- Page sections: hero with call button, menu, delivery area (neighbourhoods), hours, payment methods, contact.
- Embed schema.org `Restaurant`/`FoodEstablishment` JSON-LD as a service-area business (no street address).
- Publish on a free host and put the resulting URL into the profile's Website and Menu-link fields.
- Menu lists only the three known toast types (classic kaşarlı, sucuklu, özel karışık) with no prices until the owner supplies them.

## Capabilities

### New Capabilities
- `landing-site`: public one-page site presenting business info, menu, delivery area, hours, payment methods and contact, with local-SEO metadata.

### Modified Capabilities

## Impact

- New files under `/Users/melihcat/mucize-tost` (static HTML/CSS, no build step, no dependencies).
- External: a free hosting account/repo; Google Business Profile Website and Menu-link fields edited afterwards.
- Out of scope: custom domain, online ordering, prices, photos beyond what the owner provides, social profiles.

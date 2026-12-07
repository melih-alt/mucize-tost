# landing-site Specification

## Purpose

Provides a public one-page website that presents MUCİZE TOST's menu, delivery area, hours, payment methods and contact details, with local-SEO metadata for search engines.

## Requirements

### Requirement: Business information is published accurately
The site SHALL show the business name, phone number 0553 668 83 48, hours (every day 23:00–08:00), and the delivery neighbourhoods Emek, Gündoğdu, Yenidoğan, 71 Evler, Erenköy and Gökmeydan. It SHALL NOT show a street address.

#### Scenario: Visitor reads hours and area
- **WHEN** a visitor opens the page
- **THEN** the hours and all six delivery neighbourhoods are visible
- **AND** no street address or storefront claim appears

### Requirement: Menu section is available at a stable link
The site SHALL expose a menu section reachable at the fragment `#menu` listing klasik kaşarlı tost, sucuklu tost and özel karışık tost, and SHALL NOT display prices that the owner has not supplied.

#### Scenario: Menu link opens the menu
- **WHEN** a visitor opens the site URL with `#menu`
- **THEN** the menu section is scrolled into view with the three toast types

### Requirement: Visitors can order by phone in one tap
The site SHALL provide a call-to-action that opens a `tel:` link to the business phone number, visible without scrolling on a mobile viewport.

#### Scenario: Mobile call button
- **WHEN** a visitor on a 390px-wide viewport opens the page
- **THEN** a call button linking to the phone number is visible in the first screen

### Requirement: Payment methods are stated
The site SHALL state that cash and EFT/bank transfer are accepted and that card and contactless payment are not.

#### Scenario: Payment info shown
- **WHEN** a visitor views the payment section
- **THEN** cash and EFT are listed as accepted and card/contactless as not accepted

### Requirement: Local-SEO metadata is present
The site SHALL include a Turkish title and meta description containing "Odunpazarı" and "Eskişehir", `lang="tr"`, and schema.org JSON-LD of type `Restaurant` with name, telephone, opening hours, `areaServed`, and `priceRange` omitted.

#### Scenario: Structured data validates
- **WHEN** the page's JSON-LD is parsed
- **THEN** it is valid JSON with `@type` Restaurant, the phone number, opening hours 23:00–08:00 for all days, and the six neighbourhoods in `areaServed`

### Requirement: Site is fast and mobile-friendly
The site SHALL be static, require no JavaScript to render content, and score at least 90 on Lighthouse Performance, Accessibility and SEO on mobile.

#### Scenario: Lighthouse audit
- **WHEN** Lighthouse mobile audit runs on the published URL
- **THEN** Performance, Accessibility and SEO are each at least 90

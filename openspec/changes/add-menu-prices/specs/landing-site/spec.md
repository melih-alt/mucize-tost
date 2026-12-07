# Spec Delta

## MODIFIED Requirements

### Requirement: Menu section is available at a stable link
The site SHALL expose a menu section reachable at the fragment `#menu` listing every owner-supplied item with its price in TL, and SHALL NOT display any item or price the owner has not supplied.

#### Scenario: Menu link opens the menu
- **WHEN** a visitor opens the site URL with `#menu`
- **THEN** the menu section is scrolled into view with each item and its price

#### Scenario: Structured data matches the visible menu
- **WHEN** the page's JSON-LD is parsed
- **THEN** every visible menu item appears as a `MenuItem` with the same name and price

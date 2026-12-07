# Proposal

## Why

The menu lists three toast types without prices ("fiyat için arayın"). Visible prices and a fuller product list improve conversion and match what searchers look for.

## What Changes

- Menu shows the owner-supplied items with prices in TL.
- Menu items are exposed in structured data (`hasMenu` with `MenuItem` and `offers`).
- The "call for prices" note is removed once every item has a price.

## Capabilities

### New Capabilities

### Modified Capabilities
- `landing-site`: menu requirement changes from "no prices" to "show owner-supplied prices".

## Impact

- Edits `index.html` (menu section, JSON-LD) and re-publishes via GitHub Pages.
- Blocked on owner input: item names, descriptions, prices. Nothing is invented.

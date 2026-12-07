# Design

## Context

Menu is hand-written HTML in `index.html`; JSON-LD is an inline block. See proposal.md.

## Goals / Non-Goals

**Goals:** visible prices and matching structured data from one list of items.
**Non-Goals:** online ordering, a CMS, photos per item.

## Decisions

- Keep plain HTML; generate no code. Items are edited in two places (list and JSON-LD) and checked by a small script in the tasks.
- Prices written as "NN ₺" in text and as `offers.price` with `priceCurrency: TRY` in JSON-LD.

## Risks / Trade-offs

- [Prices drift between HTML and JSON-LD] → a check script compares them before each publish.
- [Prices change often] → single section to edit; commit and push redeploys.

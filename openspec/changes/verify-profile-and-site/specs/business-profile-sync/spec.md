# Spec Delta

## Purpose

Keeps the Google Business Profile and the MUCİZE TOST website consistent so search engines see one set of business facts.

## ADDED Requirements

### Requirement: Profile facts match the site
The live Business Profile SHALL show the same phone number, opening hours, and payment statement as the website. It SHALL show no street address.

#### Scenario: Fields compared after review
- **WHEN** the profile edits have left review
- **THEN** phone, hours 23:00-08:00 daily, and payment (no card, no contactless) equal the site's values

### Requirement: Profile links resolve
The profile's Website SHALL be the site root and its menu link SHALL be the site root with `#menu`; both SHALL return HTTP 200.

#### Scenario: Links checked
- **WHEN** the profile's website and menu link are requested
- **THEN** each responds 200 and the menu link lands on the menu section

### Requirement: Rejected edits are surfaced
Any profile edit that Google rejects or changes SHALL be reported to the owner with the field name and the live value.

#### Scenario: Edit rejected
- **WHEN** a submitted field shows a different live value than submitted
- **THEN** the discrepancy is listed in the verification report

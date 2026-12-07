# Design

## Context

Profile editing is only possible through the logged-in Chrome session; there is no API access. See proposal.md.

## Goals / Non-Goals

**Goals:** a repeatable checklist and one verification report.
**Non-Goals:** automating profile edits, monitoring over time.

## Decisions

- Verify through the profile editor UI (pending vs live badges) and the public Search panel; the editor shows "Beklemede" for unreviewed edits.
- Store the report as `docs/profile-verification.md` in the repo; plain markdown.
- Fix the site if the profile is right and the owner confirms, else fix the profile.

## Risks / Trade-offs

- [Review may take longer than 10 minutes] → re-check later; report pending items as pending, not failed.
- [Google can silently revert a field] → compare live values, not only the editor state.

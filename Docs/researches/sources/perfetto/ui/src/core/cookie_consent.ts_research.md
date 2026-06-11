# Research: sources/perfetto/ui/src/core/cookie_consent.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/cookie_consent.ts`
- Purpose: cookie-consent banner shown only when analytics is enabled and user has not acknowledged.
- Important symbols: `COOKIE_ACK_KEY`, `CookieConsent.oninit()`, and `view()` with “More details” link plus local-storage-backed “OK” dismissal.
- Dependencies/integration: reads `AppImpl.instance.analytics.isEnabled()` and `localStorage`.
- Risks/study notes: consent state is only local acknowledgment, not an analytics toggle; visibility is computed once in `oninit`, so later analytics enablement changes would not re-evaluate automatically.

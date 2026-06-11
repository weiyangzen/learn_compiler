# Research: sources/perfetto/ui/src/core/cookie_consent.scss

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/core/cookie_consent.scss`
- Purpose: styling for the cookie-consent banner.
- Important symbols/config: `.pf-cookie-consent` is absolutely positioned bottom-left, fixed width `550px`, dark background, local button styles, and hover state.
- Dependencies/integration: paired with `CookieConsent` Mithril component.
- Risks/study notes: fixed width and absolute positioning may be brittle on narrow viewports; nested `a` styling assumes buttons contain links.

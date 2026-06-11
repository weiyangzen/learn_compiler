# Research: sources/perfetto/ui/src/frontend/home_page.scss

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/frontend/home_page.scss`
- Purpose: styles the landing page, channel selector, quick-start cards, shortcuts, and privacy footer.
- Important symbols/config: `.pf-home-page`, `.pf-channel-select`, per-channel pill states, and shortcut/card layouts.
- Dependencies/integration: consumed by `home_page.ts`; uses theme mixins and CSS variables.
- Risks/study notes: channel selector relies on nth-of-type radio ordering to position the animated pill.

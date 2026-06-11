# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/screenshot_panel.scss

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Screenshots/screenshot_panel.scss`
- Purpose: styling for screenshot detail panel and tooltip images.
- Important symbols: `.pf-screenshot-panel` enforces full-height container; nested `img` limits `max-height: 100%`; `.pf-screenshot-tooltip__img` caps tooltip size at `400x400`.
- Integration role: consumed via plugin SCSS import chain to keep screenshot previews bounded.
- Risks: width is unconstrained in panel view, so very wide images rely on surrounding layout behavior.

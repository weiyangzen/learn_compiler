# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_toolbar.scss

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_toolbar.scss`
- Purpose: visual styles for the track toolbar and bulk-selection controls.
- Important symbols/config: `.pf-timeline-toolbar`, `__bulk`, `__multiselect-pill`, `__bulk-callout`.
- Dependencies/integration: used by `timeline_toolbar.ts`; relies on CSS variables for theme colors.
- Risks/study notes: mostly cosmetic, but the width again assumes `--track-shell-width` stays in sync with JS `TRACK_SHELL_WIDTH`.

# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/styles.scss

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/styles.scss`
- Purpose: full visual system for the trace info page, including page shell, cards, tabs, tables, and overrides for shared widgets.
- Important symbols: BEM block `.pf-trace-info-page` with many element/modifier classes for headers, cards, args, logs, stats tables, and component overrides.
- Dependencies: imports theme variables/mixins from `../../assets/theme`; assumes shared widget class names like `.pf-tabs`, `.pf-grid`, `.pf-section`.
- Integration role: unifies disparate tab content under one page-specific appearance.
- Risks: heavy nested overrides couple this page to internal markup/class names of shared widgets; upstream widget structure changes could silently break styling.

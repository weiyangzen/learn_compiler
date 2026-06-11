# Research: sources/perfetto/ui/src/public/canvas_colors.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/canvas_colors.ts`
- Purpose: semantic color contract used by track/overlay renderers.
- Important symbols: `CanvasColors` fields like `COLOR_BACKGROUND`, `COLOR_TEXT`, `COLOR_TIMELINE_OVERLAY`.
- Integration role: decouples renderer code from theme implementation details.
- Risk/study note: interface is theme-token only; no defaults or helpers are defined here.

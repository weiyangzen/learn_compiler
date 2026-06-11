# Research: sources/perfetto/ui/src/base/vertical_line_helper.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/vertical_line_helper.ts`
Purpose: tiny canvas helper for drawing a vertical marker at a trace time or x-position. Important symbols: `drawVerticalLineAtTime()` and private `drawVerticalLine()`. Dependencies/integration: depends on `TimeScale` for time-to-pixel mapping and mutates/restores `ctx.lineWidth`. Risk: x is floored for alignment, which affects subpixel rendering.

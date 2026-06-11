# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/gridline_helper.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/gridline_helper.ts`
- Purpose: central tick-generation utility for timeline-like views. It maps a minimum desired step size to a predefined tick pattern and emits major/medium/minor ticks over a `TimeSpan`.
- Important symbols/config: `patterns` covers fixed nanosecond-to-day scales; `getPattern(minPatternSize)` picks the first acceptable pattern; `TickType`, `Tick`, `MIN_PX_PER_STEP`, `getMaxMajorTicks(width)`, and `generateTicks(...)` are the public API.
- Dependencies/integration: relies on `../../base/time` for bigint time math and `assertTrue` for input validation. Reused by axis, minimap, notes, selection, tickmark, and track grid rendering.
- Risks/study notes: `generateTicks` computes `minStepSize` via `Number(timeSpan.duration)`, which can lose precision for very large bigint durations. Pattern coverage is finite; out-of-range requests throw. Pattern strings are developer-maintained and malformed characters fail at runtime.

# Research: sources/perfetto/ui/src/base/time_scale.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/time_scale.ts`
Purpose: map between high-precision time space and horizontal pixel space. Important symbols: `TimeScale`, cached `timePerPx`, `timeToPx`, `hpTimeToPx`, `pxToHpTime`, duration conversions, and span conversion helpers. Dependencies/integration: couples `HighPrecisionTimeSpan`, `HighPrecisionTime`, and `HorizontalBounds`; core for timeline rendering. Risks/study notes: zero/nonpositive pixel width falls back to `timePerPx = 1`, which avoids division errors but is a degraded default.

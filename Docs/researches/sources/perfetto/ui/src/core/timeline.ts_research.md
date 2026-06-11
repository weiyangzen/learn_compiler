# Research: sources/perfetto/ui/src/core/timeline.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/timeline.ts`
- Purpose: high-frequency shared timeline state: visible window, hover/highlight state, panning, zooming, fitting ranges into view, timestamp formatting, and animated viewport transitions.
- Important symbols/config: `TimelineImpl`, `pan`, `zoom`, `panIntoView`, `panSpanIntoView`, `setVisibleWindow`, `getTimeAxisOrigin`, animation internals (`animateToWindow`, `onAnimation`), constants `MIN_DURATION`, `ANIMATION_DURATION_MS`, `SPAM_DETECTION_THRESHOLD_MS`.
- Dependencies/integration: depends on high-precision time/span types, trace info, settings (`timestampFormat`, `durationPrecision`, `timezoneOverride`), and the global `raf`.
- Risks/study notes: animation spam detection intentionally falls back to instant updates if calls arrive too quickly or while animating. Time-axis origin logic supports raw trace time, UTC, trace timezone, and custom timezone via `timezoneOffsetMap`. Most setters redraw canvases only, not the full DOM.

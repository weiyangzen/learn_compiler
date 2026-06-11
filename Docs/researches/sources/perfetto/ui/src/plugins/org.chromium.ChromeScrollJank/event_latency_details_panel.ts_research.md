# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_details_panel.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeScrollJank/event_latency_details_panel.ts`
- Purpose: large, feature-rich details panel for EventLatency slices, combining raw slice details, jank diagnosis, cross-track references, and stage-breakdown comparisons.
- Important symbols: helper functions `getPath`, `findSliceInTreeByPath`, `durationDelta`; class state for `sliceDetails`, `jankySlice`, `references`, `relevantThreadStage`, `eventLatencyBreakdown`, `prev/next` breakdowns; multiple `load*()` phases.
- Dependencies/integration: tightly integrated with Chrome scroll-jank stdlib tables, `EVENT_LATENCY_TRACK`, `SCROLL_TIMELINE_TRACK`, `SCROLL_TIMELINE_V4_TRACK`, descendant-slice helpers, and `ScrollJankCauseMap`.
- Risks/study notes: complexity is in cross-linking plugin-generated slices back to raw/stdlib data. Notable risk: "next EventLatency" query orders `id > ... ORDER BY id DESC LIMIT 1`, which returns the farthest later event, not the nearest next one.

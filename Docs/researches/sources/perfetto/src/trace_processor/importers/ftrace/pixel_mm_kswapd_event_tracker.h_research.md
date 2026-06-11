# Research: sources/perfetto/src/trace_processor/importers/ftrace/pixel_mm_kswapd_event_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_mm_kswapd_event_tracker.h`
- Purpose: interface for the Pixel kswapd slice tracker.
- Important symbols: two-event lifecycle API, with cached `StringId`s for slice/arg names.
- Dependencies/integration: minimal dependency surface besides `TraceProcessorContext`.
- Risks/study notes: no public reset or validation API; incomplete wake/done pairs will be left to generic slice-tracker behavior.

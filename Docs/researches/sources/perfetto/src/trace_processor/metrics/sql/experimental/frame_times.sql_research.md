# Research: sources/perfetto/src/trace_processor/metrics/sql/experimental/frame_times.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/experimental/frame_times.sql`
- Purpose: approximates frame times and FPS for interaction/gesture windows using compositor presentation events.
- Important symbols: `InteractionEvents`, `GestureLegacyEvents`, `GestureEvents`, `InterestingSegments`, `DisplayCompositorPresentationEvents`, `FrameSegments`, `FrameTimes`, refresh-period fallback chain, `AvgSurfaceFps`, final `frame_times_output`.
- Dependencies/integration: joins slices with `SPAN_LEFT_JOIN` / `SPAN_JOIN`; supports DRM/benchmark instrumentation paths and legacy Chrome gesture markers.
- Risks/study notes: Android refresh period is explicitly “not implemented yet”; comments note divergence from TBMv2 on Android because SurfaceFlinger events are unavailable in proto traces.

# Research: sources/perfetto/ui/src/core/timeline_unittest.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/timeline_unittest.ts`
- Purpose: extensive behavioral coverage for viewport math in `TimelineImpl`.
- Important symbols/config: custom matcher `toHaveViewport`, mocked `raf.scheduleCanvasRedraw`, large matrix of tests for pan/zoom/panIntoView/panSpanIntoView and bounds clamping.
- Dependencies/integration: validates the timeline’s numeric/precision behavior without real rendering.
- Risks/study notes: animation paths are mostly bypassed via `animation: 'step'`; time-axis-origin formatting logic is not covered here.

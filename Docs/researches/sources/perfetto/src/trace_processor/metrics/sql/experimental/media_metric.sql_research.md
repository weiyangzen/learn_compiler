# Research: sources/perfetto/src/trace_processor/metrics/sql/experimental/media_metric.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/experimental/media_metric.sql`
- Purpose: derives media playback KPIs such as time to audio/video, dropped frames, seek time, roughness, and freezing.
- Important symbols: runs `chrome/chrome_processes.sql`; helper `thread_slice`; views `PlaybackStart`, `VideoStart`, `AudioStart`, `DroppedFrameCount`, seek pipeline (`SeekStart` through `ValidSeek`), `PlaybackEnd`, `VideoRoughness`, `VideoFreezing`, final `media_metric_output`.
- Dependencies/integration: heavily relies on named media slices and `debug.*` args emitted from Chromium media code.
- Risks/study notes: correlations are by `debug.id` and `upid`; traces missing those event names or args will silently reduce coverage.

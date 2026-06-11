# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_frame_reporter.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_frame_reporter.proto`
Purpose: deprecated Chrome frame-presentation/drop diagnostic payload kept for compatibility. Important symbols: `ChromeFrameReporter`, enums `State`, `FrameDropReason`, `ScrollState`, `FrameType`, and multiple booleans describing animations/checkerboarding/latency. Integration role: imported by `track_event.proto` as deprecated `chrome_frame_reporter`. Risks/study: comments explicitly point producers/consumers to a newer Chromium-side schema; treat this as legacy decode support.

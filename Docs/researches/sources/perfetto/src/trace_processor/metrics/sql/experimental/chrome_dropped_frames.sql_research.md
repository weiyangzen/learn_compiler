# Research: sources/perfetto/src/trace_processor/metrics/sql/experimental/chrome_dropped_frames.sql

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/experimental/chrome_dropped_frames.sql`
- Purpose: finds dropped `PipelineReporter` frames and emits timestamp/process metadata.
- Important symbols: `dropped_pipeline_reporter_slice`, `dropped_frames_with_upid`, `dropped_frames_with_process_info`, `chrome_dropped_frames_output`.
- Dependencies/integration: uses `slice`, `args`, `process_track`, `process`.
- Risks/study notes: drop detection hinges on `args.string_value = 'STATE_DROPPED'`; process-name cleanup strips path prefixes heuristically.

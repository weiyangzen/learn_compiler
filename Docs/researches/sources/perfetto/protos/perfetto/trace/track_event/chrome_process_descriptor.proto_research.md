# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_process_descriptor.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_process_descriptor.proto`
Purpose: Chrome-specific attributes to pair with a generic `ProcessDescriptor`. Important symbols: `process_type`, `process_priority`, `legacy_sort_index`, `host_app_package_name`, `crash_trace_id`. Integration role: embedded in `TrackDescriptor.chrome_process`. Risks/study: comments emphasize compatibility with Chromium enums without importing them; `crash_trace_id` is correlation-only, not a unique trace ID.

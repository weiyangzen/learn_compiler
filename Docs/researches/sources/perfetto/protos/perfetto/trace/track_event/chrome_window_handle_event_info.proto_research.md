# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_window_handle_event_info.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_window_handle_event_info.proto`
Purpose: Windows-specific HWND message metadata for Chrome trace events. Important symbols: `dpi`, `message_id`, `hwnd_ptr`. Integration role: optional `TrackEvent.chrome_window_handle_event_info`. Risks/study: raw window-handle pointer values are platform/debugging oriented, not portable identifiers.

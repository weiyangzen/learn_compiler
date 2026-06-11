# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_application_state_info.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_application_state_info.proto`
Purpose: typed TrackEvent payload for Chrome Android application state transitions. Important symbols: `ChromeApplicationStateInfo` and enum `ChromeApplicationState`. Integration role: optional `TrackEvent.chrome_application_state_info`. Risks/study: enum values are copied from Chromium headers, so consumers should treat numeric compatibility as external-source driven.

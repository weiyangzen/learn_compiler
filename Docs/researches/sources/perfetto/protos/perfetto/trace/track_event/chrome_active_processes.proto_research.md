# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_active_processes.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_active_processes.proto`
Purpose: tiny Chrome-specific typed TrackEvent payload listing connected PIDs. Important symbol: `ChromeActiveProcesses.pid`. Integration role: imported by `track_event.proto` as an optional typed argument. Risks/study: semantics are service-connection state, not OS process inventory.

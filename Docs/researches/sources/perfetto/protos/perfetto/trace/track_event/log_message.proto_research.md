# Research: sources/perfetto/protos/perfetto/trace/track_event/log_message.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/log_message.proto`
Purpose: TrackEvent payload for structured log lines. Important symbols: `LogMessage` with `source_location_iid`, `body_iid`, `Priority`; interned `LogMessageBody`. Integration role: optional `TrackEvent.log_message`. Risks/study: bodies and source locations are interned elsewhere, so standalone packet interpretation requires interned-data context.

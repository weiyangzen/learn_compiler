# Research: sources/perfetto/protos/perfetto/trace/track_event/chrome_message_pump.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/chrome_message_pump.proto`
Purpose: adds Chrome message-pump details to a TrackEvent. Important symbols: `sent_messages_in_queue`, `io_handler_location_iid`. Integration role: optional `TrackEvent.chrome_message_pump`. Risks/study: uses an interned source-location IID, so correct interpretation depends on matching interned data.

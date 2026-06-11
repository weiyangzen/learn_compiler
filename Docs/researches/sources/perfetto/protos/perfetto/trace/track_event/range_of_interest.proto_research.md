# Research: sources/perfetto/protos/perfetto/trace/track_event/range_of_interest.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/range_of_interest.proto`
Purpose: marks a temporal cut point for TrackEvent ingestion/filtering. Important symbol: `TrackEventRangeOfInterest.start_us`. Integration role: `TracePacket.track_event_range_of_interest`, and `ResetTraceProcessorArgs.drop_track_event_data_before` can reference this concept. Risks/study: it is a processor-side filtering hint, not an event timeline primitive.

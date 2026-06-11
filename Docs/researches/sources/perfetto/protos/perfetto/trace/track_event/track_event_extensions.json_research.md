# Research: sources/perfetto/protos/perfetto/trace/track_event/track_event_extensions.json

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/track_event_extensions.json`
Purpose: registry document allocating `TrackEvent` extension-number subranges. Important config: scope is `perfetto.protos.TrackEvent`, global range `[1000, 9999]`, with allocations for Chromium, Android system/vendor, Perfetto GPU, and Perfetto tests. Integration role: governance metadata supporting extension evolution outside the core proto. Risks/study: extension-number coordination is the point; mismatched allocation usage would be an ABI collision.

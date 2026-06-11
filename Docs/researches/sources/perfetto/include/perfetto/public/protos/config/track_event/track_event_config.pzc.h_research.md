# Research: sources/perfetto/include/perfetto/public/protos/config/track_event/track_event_config.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/config/track_event/track_event_config.pzc.h`
- Purpose: generated config message for track-event category/tag filtering and timestamp behavior.
- Key symbols: repeated string-style fields for enabled/disabled categories and tags, booleans for incremental timestamps/debug filtering/dynamic names, `timestamp_unit_multiplier`, thread-time sampling settings.
- Dependencies/integration: likely consumed by track-event data source implementation when enabling categories and timestamp policy.
- Risks/study notes: category/tag fields are declared as repeated STRING via repeated setter semantics from macros, not explicit container types in C.

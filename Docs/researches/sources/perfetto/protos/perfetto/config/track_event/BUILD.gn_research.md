# Research: sources/perfetto/protos/perfetto/config/track_event/BUILD.gn

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/track_event/BUILD.gn`
GN build wrapper for `track_event_config.proto`. It has no explicit deps and just exposes the generated config API. Study note: this stays separate from the much broader `trace_config.proto` because it configures one specific data source family.

# Research: sources/perfetto/protos/perfetto/config/track_event/track_event_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/track_event/track_event_config.proto`
Defines category/tag filtering and event emission options for track-event SDKs. Key fields are enabled/disabled category/tag globs plus sampling/filtering knobs like `disable_incremental_timestamps`, `timestamp_unit_multiplier`, `filter_debug_annotations`, `enable_thread_time_sampling`, and `filter_dynamic_event_names`. Integration-wise this config gates event selection in producers/SDKs; main risks are subtle precedence rules and differing default semantics between the C++ and C SDKs.

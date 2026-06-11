# Research: sources/perfetto/src/traced/probes/android_log/android_log_data_source.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traced/probes/android_log/android_log_data_source.h`
- Purpose: declares the Android log probe, its config/state, and virtual seams used by tests.
- Important fields: tag filter backing storage plus `StringView` set, event-format lookup map, paged parse buffer, socket watch state, and counters in `Stats`. The virtual `ReadEventLogDefinitions` and `ConnectLogdrSocket` are the main testability hooks.

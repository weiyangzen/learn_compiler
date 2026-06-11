# Research: sources/perfetto/src/traced/probes/ps/BUILD.gn

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/ps/BUILD.gn`
Build file for the process-stats probe. `source_set("ps")` packages `process_stats_data_source.*` with tracing core, process-stats protobufs, base/common helpers, and `..:data_source`; tests add generated C++ protobufs plus trace-writer/test task-runner support. Integration role is straightforward GN exposure; study note: tests cover both protobuf-decoded behavior and mocked `/proc` traversal.

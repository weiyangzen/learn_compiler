# Research: sources/perfetto/src/tracing/test/tracing_module3.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/tracing_module3.cc`
Compatibility test for deprecated namespacing via `PERFETTO_TRACK_EVENT_NAMESPACE`. It defines categories and static storage under `deprecated_ns`, registers `deprecated_ns::TrackEvent`, then emits an event; useful when auditing macro backward compatibility.

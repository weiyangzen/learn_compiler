# Research: sources/perfetto/src/traced/probes/statsd_client/common.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/statsd_client/common.cc`
Builds a serialized `StatsdShellSubscription` from a `DataSourceConfig` carrying `StatsdTracingConfig`. Important helpers are `AddPullAtoms` and `AddPushAtoms`; pull atoms inherit package filters and default to `5000ms` unless `pull_frequency_ms` is present, and both raw and non-raw atom ID fields are accepted. Dependencies are statsd config/shell protobufs and `protozero::HeapBuffered`; risk/study note: empty config returns empty serialization, and duplicate/raw+non-raw atom IDs are not deduplicated here.

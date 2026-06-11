# Research: sources/perfetto/src/traced/probes/statsd_client/BUILD.gn

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/statsd_client/BUILD.gn`
Build file for the statsd client probe. It packages `common.*` and `statsd_binder_data_source.*` with both pbzero and generated protobufs, Android internal headers/lazy loader, proto ring buffer support, and common probe dependencies; tests cover only `common.cc`. Integration role is GN wiring for Android statsd subscription support; study note: binder data-source behavior itself is not unit-tested in this subset.

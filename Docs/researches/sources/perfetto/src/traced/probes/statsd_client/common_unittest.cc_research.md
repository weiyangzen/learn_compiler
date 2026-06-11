# Research: sources/perfetto/src/traced/probes/statsd_client/common_unittest.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/statsd_client/common_unittest.cc`
Minimal tests for `CreateStatsdShellConfig`: empty input serializes to `""`, and a single raw push atom becomes one pushed matcher with the expected atom ID. Dependencies are generated statsd config protos and pbzero shell subscription decoders. Integration role is sanity checking config translation; risk/study note: pull configs, package filters, multiple atoms, and duplicate handling are untested here.

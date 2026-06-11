# Research: sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow_unittest.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/connected_flow/connected_flow_unittest.cc`
Single regression-style test ensuring NULL input returns an empty result table even when slice storage is non-empty. This validates the null-constraint branch only. Missing coverage includes direct/incoming/outgoing traversal semantics, relative expansion, duplicate suppression, and graph caching behavior.

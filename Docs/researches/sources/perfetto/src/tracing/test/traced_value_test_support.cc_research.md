# Research: sources/perfetto/src/tracing/test/traced_value_test_support.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/traced_value_test_support.cc`
Utility for decoding serialized `DebugAnnotation` protos into a compact JSON-like string for assertions. `WriteAsJSON` walks scalar, dict, array, and pointer fields recursively; this is test support only, and output is deliberately approximate rather than strict JSON.

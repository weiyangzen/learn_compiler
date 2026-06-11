# Research: sources/perfetto/protos/perfetto/trace/ftrace/test_bundle_wrapper.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/ftrace/test_bundle_wrapper.proto`
Small test-only wrapper schema. `TestBundleWrapper` surrounds repeated `FtraceEventBundle` with optional `before/after` strings, and the TODO notes it belongs near ftrace-reader tests. Dependency is `ftrace_event_bundle.proto`; role is fixture packaging, not production trace ABI.

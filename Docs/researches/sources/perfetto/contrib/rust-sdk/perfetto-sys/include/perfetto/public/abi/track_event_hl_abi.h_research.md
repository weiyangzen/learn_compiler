# Research: sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_hl_abi.h

Source group: `group-007458-22605e44c83b`
Grouped report: `Docs/researches/groups/group-007458-22605e44c83b_research.md`

## `sources/perfetto/contrib/rust-sdk/perfetto-sys/include/perfetto/public/abi/track_event_hl_abi.h`
High-level C ABI for emitting track events in one call. It defines a tagged union model for proto fields, track/timestamp/counter/debug-arg/flow extras, nested track descriptions, and `PerfettoTeHlEmitImpl`. Integration role is code-size-friendly event emission for common cases; risk is complexity of the tagged-union API and strict null-terminated-array conventions.

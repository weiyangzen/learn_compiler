# Research: sources/perfetto/src/trace_processor/importers/proto/stack_profile_sequence_state.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/stack_profile_sequence_state.h`
Header for the stack-profile custom state, exposing only `FindOrInsertMapping` and `FindOrInsertCallstack` while keeping all interned-string/frame helpers private. The key structural detail is the `OptionalUniquePidAndIid` cache key with custom hashing, which explains why identical interned IDs may resolve differently depending on process context. Study this before consumers like track-event callstack import, because it defines the boundary between raw interned proto IDs and durable stack-profile table IDs.

# Research: sources/perfetto/protos/perfetto/trace/profiling/profile_common.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/profiling/profile_common.proto`
Purpose: defines shared interning and symbolization types for profiling data. Important symbols: `InternedString`, `Line`, `AddressSymbols`, `ModuleSymbols`, `Mapping`, `Frame`, `Callstack`. Integration role: reused by `ProfilePacket`, `HeapGraph`, and `TrackEvent` inline-vs-interned callstack concepts. Risks/study: several fields are IID-based with strict “0 means unset” semantics; `Frame.mapping_id` requires `rel_pc` when set.

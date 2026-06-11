# Research: sources/perfetto/src/trace_processor/importers/proto/gpu_counter_sequence_state.h

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/gpu_counter_sequence_state.h`
Defines per-packet-sequence custom state for GPU counter parsing: `custom_groups_inserted` caches which interned counter descriptor IIDs have already emitted custom group rows. The comment is important: IID-only keys are safe because the cache lives at `IncrementalState` scope, matching interned-data scoping per producer/sequence. Integration role is preventing duplicate `gpu_counter_group` inserts for the interned descriptor path. Risk: if sequence scoping assumptions ever change, IID-only caching would become unsafe.

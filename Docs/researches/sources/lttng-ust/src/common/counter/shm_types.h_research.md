# Research: sources/lttng-ust/src/common/counter/shm_types.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/shm_types.h`
Purpose: basic SHM object/table/handle type definitions. It models memory-backed vs. fd-backed objects, allocation cursors, and the handle-to-table indirection used by pointer access helpers. Integration role is foundational type plumbing for all counter shared-memory operations. Risk: flexible-array `objects[]` layout means size/accounting bugs here would corrupt every consumer.

# Research: sources/perfetto/src/trace_processor/importers/common/thread_state_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/thread_state_tracker.h`
Declares the thread-state derivation API and the `RelatedRows` cache used to find/update the last row per `utid`. Important separation: one set of methods is for inferring states from system events, another for direct thread-state event streams. Integration role is building queryable scheduling state independent of the raw source format. Study note: open states are represented with `dur = -1`, mirroring slice pending semantics.

# Research: sources/perfetto/src/trace_processor/importers/common/stack_profile_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/stack_profile_tracker.h`
Declares the callsite interning helper and its custom row hasher. Dependencies are only storage tables and `FlatHashMap`; integration role is narrow but foundational for profile sample normalization. Study note: equality for table rows must remain stable for dedup correctness.

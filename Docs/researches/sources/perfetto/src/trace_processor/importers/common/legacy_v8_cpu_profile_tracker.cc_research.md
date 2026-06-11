# Research: sources/perfetto/src/trace_processor/importers/common/legacy_v8_cpu_profile_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/legacy_v8_cpu_profile_tracker.cc`
Implements legacy V8/Node CPU profile ingestion by translating raw callsite IDs into interned frames/callsites and then emitting `cpu_profile_stack_sample` rows. Core flow: `SetStartTsForSessionAndPid` initializes session state and a dummy mapping, `AddCallsite` handles both parent-based V8 and child-based DevTools topology, `AddDeltaAndGetTs` reconstructs absolute time, and `AddSample` resolves `utid` then inserts a sample. Dependencies are `ProcessTracker`, `MappingTracker`, `StackProfileTracker`, `TraceSorter::Sink`, and stats for invalid samples. Risks are strict ordering assumptions and mutation of already-inserted child callsites’ parent/depth if children arrive before parents.

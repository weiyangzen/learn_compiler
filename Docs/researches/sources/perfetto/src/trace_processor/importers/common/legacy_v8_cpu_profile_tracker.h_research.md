# Research: sources/perfetto/src/trace_processor/importers/common/legacy_v8_cpu_profile_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/legacy_v8_cpu_profile_tracker.h`
Declares the legacy V8 profile tracker state keyed by `(session_id, pid)`. Important internals: `State` stores rolling timestamp, raw-to-interned callsite mapping, inferred parents, and a `DummyMemoryMapping*`; the class is also a `TraceSorter::Sink`. Integration role is bridging a non-native profile format into Perfetto’s generic stack-profile tables. Study note: state is per session+pid, so concurrent sessions within one process are intentionally isolated.

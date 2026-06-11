# Research: sources/perfetto/src/trace_processor/importers/common/system_info_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/system_info_tracker.h`
Declares a lazily-created `Destructible` tracker stored on `TraceProcessorContext`. Important API is `GetOrCreate`, `SetKernelVersion`, `SetNumCpus`, and optional getters. Integration role is ephemeral context state available to importers needing kernel-version gating. Study note: unlike `MachineTracker`, this tracker does not write to storage directly.

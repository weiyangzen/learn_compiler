# Research: sources/perfetto/src/trace_processor/importers/common/machine_tracker.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/machine_tracker.h`
Declares the machine metadata tracker and exposes `machine_id()`. Important configuration surface is minimal: setters directly mirror `MachineTable` columns, and `BytesToGB` is a reusable helper. Integration role is a context-owned singleton-like service for machine-scoped inserts. Study note: unlike `SystemInfoTracker`, this writes durable SQL-visible rows.

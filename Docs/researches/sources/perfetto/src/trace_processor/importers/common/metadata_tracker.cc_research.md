# Research: sources/perfetto/src/trace_processor/importers/common/metadata_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/metadata_tracker.cc`
This is a thin adapter from per-context calls to `GlobalMetadataTracker`, always supplying `context_->machine_id()` and `context_->trace_id()`. `SetMetadata`, `AppendMetadata`, `GetMetadata`, and `SetDynamicMetadata` are pure delegation. Integration role is scoping metadata rows to the active machine/trace without repeating IDs at call sites. Risk is minimal; study note: actual storage semantics live entirely in the global tracker.

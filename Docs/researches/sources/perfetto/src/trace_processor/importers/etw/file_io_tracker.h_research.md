# Research: sources/perfetto/src/trace_processor/importers/etw/file_io_tracker.h

Source group: `group-007506-47b39bdd4529`
Grouped report: `Docs/researches/groups/group-007506-47b39bdd4529_research.md`

## `sources/perfetto/src/trace_processor/importers/etw/file_io_tracker.h`
- Purpose: declares an ETW file-I/O tracker that converts Windows `FileIo` events into Perfetto slices, correlating start/end operations via IRP (`using Irp = uint64_t`).
- Important symbols:
  - `EventType`: ETW opcode enum covering create/read/write/info/end/path/filter variants; array sizing relies on contiguous numeric range from `kMinValue` to `kMaxValue`.
  - `FileInfoClass`: large enum for `FILE_INFORMATION_CLASS`; used for readable argument rendering.
  - `FileIoTracker` parse entrypoints: `ParseFileIoCreate`, `ParseFileIoDirEnum`, `ParseFileIoInfo`, `ParseFileIoReadWrite`, `ParseFileIoSimpleOp`, `ParseFileIoOpEnd`, `ParseFileIoPathOperation`, plus `OnEventsFullyExtracted`.
  - Matching helpers: `StartEvent`, `EndEvent`, `EndUnmatchedStart`, `RecordUnmatchedEnd`, `RecordEventWithoutIrp`.
  - State: `started_events_` stores unmatched starts by IRP; `StartedEvent` captures `name`, `timestamp`, `utid`.
- Dependencies:
  - `protozero::ConstBytes` for raw ETW payloads.
  - `SliceTracker`, `TraceStorage`, `TraceProcessorContext`, `Variadic`/`StringId` plumbing from trace processor core.
- Integration role: this is the ETW importer-side adapter between decoded event payloads and Perfetto slice storage, with interned argument names pre-cached in members for performance.
- Risks:
  - Header promises correlation logic but implementation is absent here; correctness of zero-duration fallback and unmatched event labeling cannot be verified from this file alone.
  - Array indexing helpers depend on enum ranges staying dense and bounded.
  - `started_events_` keyed only by IRP implies collisions or reused IRPs would be sensitive if ETW semantics permit reuse.
- Study notes:
  - Constructor likely interns all `StringId` members and seeds `event_types_` / `file_info_classes_`.
  - `OnEventsFullyExtracted` is the cleanup hook for dangling starts, important for partial/malformed traces.
  - The class distinguishes operations with and without IRP; those without correlation are explicitly recorded as zero-duration events.

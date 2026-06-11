# Research: sources/perfetto/src/trace_processor/importers/common/synthetic_tid.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/synthetic_tid.h`
Defines two inline helpers for composing and recognizing synthetic TIDs by packing PID high 32 bits and TID low 32 bits into an `int64_t`. Integration role is supporting trace sources where TID alone is not globally unique. Risk: bit-packing assumes inputs fit intended widths/sign expectations; negative values or oversized IDs would be ambiguous. Study note: `IsSyntheticTid` is heuristic, not a tagged type check.

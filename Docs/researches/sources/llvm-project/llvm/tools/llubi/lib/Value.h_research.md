# Research: sources/llvm-project/llvm/tools/llubi/lib/Value.h

Source group: `group-007197-769ccc9c4249`
Grouped report: `Docs/researches/groups/group-007197-769ccc9c4249_research.md`

## `sources/llvm-project/llvm/tools/llubi/lib/Value.h`
Defines the runtime value model: per-bit `Byte`, `StorageKind`, tri-state `BooleanKind`, provenance-carrying `Pointer`, and tagged-union `AnyValue` for scalar/aggregate/poison/void values. Important semantics are encoded here: undef exists only at byte granularity, pointers carry an optional `MemoryObject` plus raw address, and aggregates recursively contain `AnyValue`. Integration role is the ABI of the interpreter runtime; risks/study notes are that pointer provenance is intentionally simplified, `Byte` semantics are subtle but central to UB modeling, and aggregate/scalar distinctions drive many executor code paths.

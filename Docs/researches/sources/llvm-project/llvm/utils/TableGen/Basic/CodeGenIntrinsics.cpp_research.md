# Research: sources/llvm-project/llvm/utils/TableGen/Basic/CodeGenIntrinsics.cpp

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/CodeGenIntrinsics.cpp`
- Purpose: parses `Intrinsic` records into validated `CodeGenIntrinsic` objects and builds sorted target-grouped intrinsic tables.
- Important symbols: `CodeGenIntrinsicContext`, `CodeGenIntrinsicTable`, `CodeGenIntrinsicMap`, `CodeGenIntrinsic::setProperty`, `setDefaultProperties`, `getValueAsIRMemLocation`, `CheckDuplicateIntrinsics`, `CheckTargetIndependentIntrinsics`, `CheckOverloadSuffixConflicts`, `doesSuffixLookLikeMangledType`.
- Dependencies/integration/risk/study notes: depends on `RecordKeeper`, `SDNodeProperties`, `MemoryEffects`, overload/type-info records, and intrinsic property defs; enforces name/prefix rules, overload index validity, return/parameter constraints, and argument pretty-printer metadata; notable risks are subtle overload-suffix conflicts, property-order-sensitive memory effect composition, and many fatal validations intended to stop malformed `.td` schemas early.

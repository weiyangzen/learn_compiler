# Research: sources/llvm-project/llvm/utils/TableGen/SubtargetEmitter.cpp

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/SubtargetEmitter.cpp`
Purpose: TableGen backend `gen-subtarget` that emits subtarget enums, feature/CPU lookup tables, itinerary/scheduler tables, `MCSubtargetInfo`/`TargetSubtargetInfo` glue, HW-mode helpers, and predicate expansion code. Important symbols: `SubtargetEmitter`, `SchedClassTables`, `emitMCDesc`, `emitSchedModel`, `genSchedClassTables`, `findWriteResources`, `findReadAdvance`, `parseFeaturesFunction`, and the `GET_SUBTARGETINFO_*` / MC-analysis macro fragments; core deps are `CodeGenTarget`, `CodeGenSchedModels`, `PredicateExpander`, `SubtargetFeatureInfo`, `RecordKeeper`, and MC scheduling structs. Integration/risk/study notes: this is the central lowering point from TableGen scheduling/features to generated C++; it has many hard failures for inconsistent or missing processor resources, special-cases AArch64 aliasing and MC-vs-non-MC predicate expansion, and still has explicit TODO/limitations around inherited proc models and repeated resource intervals, so schedule/resource bugs will often surface here as generation-time asserts or fatal errors.

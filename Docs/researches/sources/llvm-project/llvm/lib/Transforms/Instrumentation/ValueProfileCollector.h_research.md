# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfileCollector.h

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfileCollector.h`
- Purpose: public utility API for passes that need to discover value-profiling sites.
- Important symbols/config: `CandidateInfo` couples the profiled value, insertion point, and annotated instruction; collector is move/copy disabled and hides implementation behind `unique_ptr`.
- Dependencies/integration: intended for PGO instrumentation users; depends only on `InstrProfValueKind`, `Function`, and `TargetLibraryInfo`.
- Risks/study notes: header emphasizes evaluation-point vs use-point distinction, which is the main correctness constraint when writing plugins.

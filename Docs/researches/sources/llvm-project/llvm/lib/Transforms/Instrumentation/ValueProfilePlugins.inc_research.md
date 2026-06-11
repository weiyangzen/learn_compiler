# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfilePlugins.inc

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfilePlugins.inc`
- Purpose: concrete plugin set for `ValueProfileCollector`, covering memop sizes, indirect-call targets, and vtable targets.
- Important symbols/config: `MemIntrinsicPlugin`, `IndirectCallPromotionPlugin`, and `VTableProfilingPlugin`; `VP_PLUGIN_LIST` registers them.
- Dependencies/integration: uses `InstVisitor`, `TargetLibraryInfo`, `IndirectCallVisitor` helpers, and external flag `MemOPOptMemcmpBcmp` for `memcmp`/`bcmp` profiling.
- Risks/study notes: vtable profiling skips sites whose next legal insertion point is missing; memop plugin intentionally ignores constant lengths; registration is textual macro-based, so adding/removing plugins changes collector behavior globally.

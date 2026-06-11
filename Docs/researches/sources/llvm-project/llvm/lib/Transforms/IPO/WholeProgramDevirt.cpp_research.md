# Research: sources/llvm-project/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp

Source group: `group-006653-6bc5b93c7dfb`
Grouped report: `Docs/researches/groups/group-006653-6bc5b93c7dfb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/WholeProgramDevirt.cpp`

Purpose: implements whole-program devirtualization across regular LTO, ThinLTO export/import, hybrid split-LTO, and speculative non-LTO mode. It optimizes virtual calls using type metadata and summaries, supporting direct-call devirtualization, virtual constant propagation, uniform/unique return-value folding, and x86_64 branch funnels.

Important symbols/configuration:
- CLI controls: `ClSummaryAction`, `ClReadSummary`, `ClWriteSummary`, `ClDevirtualizeSpeculatively`, `ClThreshold`, `WholeProgramVisibility`, `DisableWholeProgramVisibility`, `SkipFunctionNames`, `WholeProgramDevirtKeepUnreachableFunction`, `DevirtCheckMode`.
- Statistics/debugging: `STATISTIC` counters, `DEBUG_COUNTER(CallsToDevirt)`.
- Data structures:
  - `PatternList`: glob-based skip list.
  - `VTableSlot` / `VTableSlotSummary`: `(typeid, byte offset)` keys for a virtual function slot.
  - `VirtualCallSite`, `CallSiteInfo`, `VTableSlotInfo`: group IR and summary callsites, including constant-argument partitions.
  - `DevirtModule`: IR-level engine for regular LTO / import / testing / speculative mode.
  - `DevirtIndex`: summary-only ThinLTO export engine.
- Core helpers:
  - `findLowestOffset`, `setBeforeReturnValues`, `setAfterReturnValues`, `rebuildGlobal`: allocate and materialize storage before/after vtables for virtual constant propagation.
  - `buildTypeIdentifierMap`, `scanTypeTestUsers`, `scanTypeCheckedLoadUsers`: discover devirtualizable callsites from `llvm.type.test`, `llvm.public.type.test`, and `llvm.type.checked.load[_relative]`.
  - `tryFindVirtualCallTargets`: resolve candidate callees from vtable metadata or summary vtable function tables.
  - `trySingleImplDevirt`, `applySingleImplDevirt`: direct-call rewrite when all targets collapse to one implementation.
  - `tryVirtualConstProp`, `tryUniformRetValOpt`, `tryUniqueRetValOpt`, `applyVirtualConstProp`: constant-return optimizations for readnone integer-return virtuals.
  - `tryICallBranchFunnel`, `applyICallBranchFunnel`: synthesize `llvm.icall.branch.funnel` dispatch helpers on x86_64 with retpoline.
  - `importResolution`: applies ThinLTO-exported WPD resolutions from `TypeIdSummary`.
  - Visibility helpers: `hasWholeProgramVisibility`, `updateVCallVisibilityInModule`, `updatePublicTypeTestCalls`, `getVisibleToRegularObjVtableGUIDs`, `updateVCallVisibilityInIndex`, `updateIndexWPDForExports`.

Dependencies/integration:
- Heavy dependence on LLVM type metadata, summary index/YAML I/O, AA, dominator trees, block frequency info, evaluator, call promotion utils, `LowerTypeTests`, and profile summary support.
- Export/import paths communicate through `TypeIdSummary::WPDRes`, additional synthetic globals/aliases, and imported symbol names.
- Interacts with CFI/type tests by preserving or synthesizing `llvm.type.test` uses when unresolved calls still require runtime checks.
- Visibility updating bridges frontend/linker assertions and WPD legality.

Risks:
- Correctness is tightly coupled to metadata quality (`MD_type`, `MD_vcall_visibility`, type test intrinsics, summary contents). Missing or stale metadata causes conservative bailouts or wrong optimization opportunities.
- Multiple modes share machinery; subtle conditions around export/import/speculative mode change legality materially.
- Promotion/naming of local targets is brittle: local summaries with multiple copies, comdats, and later exporting require careful name rewriting.
- Virtual constant propagation rewrites vtable globals/aliases and depends on alignment, padding heuristics, and evaluator success.
- Branch funnels are target-specific and gated by retpoline/x86_64 assumptions; misuse would break later lowering.
- The pass deliberately erases `MD_vcall_visibility` after lowering, affecting later GlobalDCE reasoning.

Study notes:
- Start with `DevirtModule::run()`; it shows mode dispatch and the high-level pipeline.
- `CallSlots` is the central join point between discovered callsites and `(typeid, offset)` target analysis.
- ThinLTO has two conceptually separate implementations here: `DevirtIndex` for summary-only export and `DevirtModule` for IR import/apply.
- The file also contains whole-program-visibility upgrade logic, not just call rewriting.

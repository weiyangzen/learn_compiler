# Research: sources/llvm-project/llvm/lib/Transforms/HipStdPar/HipStdPar.cpp

Source group: `group-006643-4b513e4be458`
Grouped report: `Docs/researches/groups/group-006643-4b513e4be458_research.md`

## `sources/llvm-project/llvm/lib/Transforms/HipStdPar/HipStdPar.cpp`
- Purpose: implements three module passes for HIP stdpar offload: accelerator code selection, allocation interposition, and math call/intrinsic fixups.
- Important symbols: `HipStdParAcceleratorCodeSelectionPass::run()` marks AMDGPU kernel roots and prunes unreachable code; `maybeHandleGlobals()` either validates TLS/global support or rewrites globals through a symbol indirection table; `HipStdParAllocationInterpositionPass::run()` replaces known alloc/free/new/delete entry points using `ReplaceMap`/`HiddenMap`; `HipStdParMathFixupPass::run()` rewrites problematic math libcalls/intrinsics to `__hipstdpar_*`.
- Dependencies/integration: uses call graph analysis, IR mutation utilities, module global helpers, diagnostics, and runtime ABI conventions such as `__hipstdpar_symbol_indirection_table` and replacement runtime symbol names.
- Risks: indirect calls are intentionally not treated as reachable, so aggressive dead stripping is a documented limitation; unsupported `thread_local` usage hard-fails by diagnosing and clearing the module; indirection-table validation is shape-based and will clear the module on mismatch; constant-expression use chains are only supported for GEP/addrspacecast/ptrtoint.
- Study notes: the file mixes policy and ABI glue. The runtime naming tables (`ReplaceMap`, `HiddenMap`, `MathLibToHipStdPar`) are effectively the external contract, while `clearModule()` is the fail-closed behavior when the device subset is violated.

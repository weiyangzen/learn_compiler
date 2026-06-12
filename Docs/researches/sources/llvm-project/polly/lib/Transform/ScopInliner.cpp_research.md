# Research: sources/llvm-project/polly/lib/Transform/ScopInliner.cpp

## Purpose

`ScopInliner.cpp` implements a CGSCC pass that marks functions as always-inline when the entire function is detected as a SCoP. It is intended for use with full-function Polly detection so calls to functions that are themselves fully polyhedral can be inlined before later Polly transformations.

## Important APIs and Data Structures

- `runScopInlinerImpl(Function *F, SCC_t &SCC, IntrusiveRefCntPtr<vfs::FileSystem> FS)`: templated implementation shared by SCC representations.
- `polly::ScopInlinerPass::ScopInlinerPass(...)`: constructor that enforces `polly::PollyAllowFullFunction`.
- `polly::ScopInlinerPass::run(LazyCallGraph::SCC &SCC, CGSCCAnalysisManager &AM, LazyCallGraph &CG, CGSCCUpdateResult &UR)`: new pass manager entry point.
- Local analysis managers (`LoopAnalysisManager`, `FunctionAnalysisManager`, `CGSCCAnalysisManager`, `ModuleAnalysisManager`) are created and cross-registered inside the implementation.

## Control Flow

The pass rejects SCCs with more than one node to avoid recursive or cyclic inlining. It also rejects null functions and declarations. For a single concrete function, it constructs a `PassBuilder`, registers analysis managers, computes dominator tree, scalar evolution, loop info, region info, alias analysis, and optimization remark emitter, then runs `ScopDetection` on the function.

If `ScopDetection::ValidRegions` contains the top-level region, the function is marked with `AlwaysInline`, an `AlwaysInlinerPass` is run over the parent module, and the pass reports a change when the module pass does not preserve all analyses. Otherwise it leaves the function untouched.

## Dependencies

The file depends on Polly `ScopDetection`, `ScopInliner`, `Options`, Polly debug support, LLVM call graph and lazy call graph infrastructure, pass builder analysis registration, region/dominator/loop/scalar-evolution analyses, optimization remarks, and LLVM's IPO `AlwaysInlinerPass`.

## Integration Points

The exported pass is a CGSCC pass for the new pass manager. It integrates Polly SCoP detection with LLVM's always inliner by adding a function attribute and immediately running a module pass. It requires `-polly-allow-full-function`; without that setting the constructor calls `report_fatal_error` because the heuristic depends on the entry block being part of the SCoP.

## Risks

The pass builds fresh analysis managers rather than using the CGSCC analysis manager supplied to `run`, so it may recompute analyses and may not share cached results with the surrounding pipeline. Running a module pass from a CGSCC pass is invasive and returns broad invalidation when changes occur. The heuristic only handles trivial one-function SCCs and declarations are skipped.

There is a typo in the fatal error text (`heurtistic`) but it is not behavioral.

## Test and Build Signals

Tests should cover rejection of multi-node SCCs, declarations, full-function SCoPs, and non-full-function SCoPs. A full-function SCoP should gain `alwaysinline` and trigger the always inliner. Construction should fail clearly if `PollyAllowFullFunction` is disabled. Build coverage needs LLVM new pass manager, region analysis, ScopDetection, and AlwaysInliner symbols.

# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp

Source group: `group-006685-b3b2c609d841`
Grouped report: `Docs/researches/groups/group-006685-b3b2c609d841_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SimplifyCFGPass.cpp`
- Purpose: pass driver/orchestrator for CFG simplification, dead block removal, block merging, and related peephole control-flow cleanup.
- Important symbols/config:
  - CLI overrides: `bonus-inst-threshold`, `keep-loops`, `switch-range-to-icmp`, `switch-to-lookup`, `forward-switch-cond`, `hoist-common-insts`, `sink-common-insts`, `speculate-unpredictables`.
  - Driver helpers: `performBlockTailMerging`, `tailMergeBlocksWithSimilarFunctionTerminators`, `iterativelySimplifyCFG`, `simplifyFunctionCFGImpl`, `applyCommandLineOverridesToOptions`.
  - Pass frontends: `SimplifyCFGPass` (new PM) and `CFGSimplifyPass` (legacy PM).
- Dependencies: `DomTreeUpdater`, `TargetTransformInfo`, `AssumptionCache`, `SimplifyCFGOptions`, `removeUnreachableBlocks`, and the external `simplifyCFG` utility implementation.
- Integration role:
  - Runs an outer cleanup loop: remove unreachable blocks -> tail-merge terminal blocks -> iteratively call `simplifyCFG` until convergence -> rerun unreachable cleanup if needed.
  - Optionally preserves dominator tree when `RequireAndPreserveDomTree` is enabled.
  - Renumbers blocks after successful new-PM execution.
- Risks:
  - This file is mostly orchestration; core rewrites live elsewhere, so behavior depends on `simplifyCFG(...)`.
  - Tail merging is intentionally conservative: only `ret`/`resume`, no `musttail`, no `experimental_deoptimize`, no token operands.
  - Iteration has a hard convergence guard (`< 2000`) to catch non-converging simplification loops.
  - Command-line flags mutate pass options at construction time, so runtime behavior can differ from default pipeline configuration.
- Study notes:
  - Best read as a pass wrapper, not as the implementation of CFG transforms.
  - Tail merging is the notable local transform here; everything else is scheduling and analysis preservation.

# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/SpeculativeExecution.cpp

Source group: `group-006685-b3b2c609d841`
Grouped report: `Docs/researches/groups/group-006685-b3b2c609d841_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/SpeculativeExecution.cpp`
- Purpose: hoists instructions out of simple conditional regions to enable speculative execution, mainly for branch-divergent targets such as GPUs.
- Important symbols/config:
  - CLI knobs: `spec-exec-max-speculation-cost`, `spec-exec-max-not-hoisted`, `spec-exec-only-if-divergent-target`.
  - Main logic: `runImpl`, `runOnBasicBlock`, `considerHoistingFromTo`, `ComputeSpeculationCost`.
  - Pass frontends: `SpeculativeExecutionPass` and `SpeculativeExecutionLegacyPass`.
- Dependencies: relies on `TargetTransformInfo` for branch-divergence gating and per-instruction cost, plus `isSafeToSpeculativelyExecute`.
- Integration role:
  - Matches simple triangle/diamond CFG shapes and hoists safe, cheap instructions from the taken block into the predecessor.
  - Preserves CFG; later passes are expected to capitalize on the hoisted code or sink it back if unhelpful.
- Risks:
  - Very shape-limited: only simple if-then / if-else / degenerate diamond patterns.
  - Cost model is whitelist-based; anything not explicitly allowed gets invalid cost and is never hoisted.
  - Debug intrinsics are intentionally left behind to avoid changing source variable visibility semantics.
  - Profitability is heuristic: too many speculative instructions or too many unhoisted leftovers aborts the transform.
- Study notes:
  - This is more aggressive than SimplifyCFG’s local speculation, but still bounded by simple structural and cost checks.
  - The hoist loop depends on “all preceding uses from the source block already hoisted”, so source-block order matters.

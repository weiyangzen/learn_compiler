# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/MakeGuardsExplicit.cpp

Source group: `group-006680-9345ccef5fb4`
Grouped report: `Docs/researches/groups/group-006680-9345ccef5fb4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/MakeGuardsExplicit.cpp`
- Purpose: converts `llvm.experimental.guard` intrinsics into explicit widenable branches to a deopt block.
- Important symbols/configuration:
  - `turnToExplicitForm()` delegates the actual CFG rewrite to `makeGuardControlFlowExplicit(...)` and then erases the original guard call.
  - `explicifyGuards(Function &F)` finds guard calls and materializes/updates the deopt intrinsic declaration.
- Dependencies/integration:
  - Depends on guard-specific helpers from `Analysis/GuardUtils.h` and `Transforms/Utils/GuardUtils.h`.
  - Uses `isGuard()` for detection and `isWidenableBranch()` for a postcondition assert.
  - Pass entry is `MakeGuardsExplicitPass::run`; preserves nothing on change.
- Behavior:
  - Scans the full function for guard intrinsics.
  - Ensures the module has `llvm.experimental.deoptimize` with the function return type and matching calling convention.
  - Rewrites each guard into an explicit branch form that retains widenability through `llvm.experimental.widenable.condition`.
- Risks:
  - This is a CFG-transforming pass with correctness delegated to helper utilities; the local file mainly orchestrates and asserts invariants.
- Study notes:
  - Useful to read alongside the guard utility helpers, since most semantics live there rather than in this file.

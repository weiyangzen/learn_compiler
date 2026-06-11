# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LowerGuardIntrinsic.cpp

Source group: `group-006679-68dccccb0c11`
Grouped report: `Docs/researches/groups/group-006679-68dccccb0c11_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LowerGuardIntrinsic.cpp`
- Purpose: lowers `llvm.experimental.guard` into explicit control flow that conditionally calls `llvm.experimental.deoptimize`, after which guards are no longer widenable.
- Important symbols: `lowerGuardIntrinsic()` first cheaply checks for any guard declaration/users in the module, collects guard calls in the current function, materializes the matching deopt intrinsic declaration for the function return type, then lowers each guard via `makeGuardControlFlowExplicit(..., false)` and erases the original call.
- Key dependencies: `Intrinsics.h` for guard/deopt declarations and `Transforms/Utils/GuardUtils.h` for the actual CFG rewrite helper.
- Integration role: new PM function pass `LowerGuardIntrinsicPass`; returns `PreservedAnalyses::none()` on change.
- Risks: the pass intentionally freezes guard semantics into explicit deopt control flow, so later guard-combining/widening opportunities are lost. It assumes the utility helper correctly preserves calling convention and function return typing.
- Study notes: the file is mostly a thin driver around `makeGuardControlFlowExplicit`; if behavior matters, the real details are in `GuardUtils`.

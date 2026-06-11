# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LowerWidenableCondition.cpp

Source group: `group-006680-9345ccef5fb4`
Grouped report: `Docs/researches/groups/group-006680-9345ccef5fb4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LowerWidenableCondition.cpp`
- Purpose: replaces `llvm.experimental.widenable.condition` calls with constant `true`.
- Important symbols/configuration:
  - `lowerWidenableCondition(Function &F)` does the whole transform.
  - Uses `Intrinsic::getDeclarationIfExists()` to cheaply skip functions/modules without the intrinsic.
- Dependencies/integration:
  - Minimal dependencies: IR intrinsics, calls, small vectors.
  - Function pass entry is `LowerWidenableConditionPass::run`; preserves nothing on change, everything otherwise.
- Behavior:
  - Collects only widenable-condition calls belonging to the current function.
  - Replaces all uses with `i1 true`, then erases the calls.
- Risks:
  - No CFG or analysis repair needed, but this intentionally discards widenability semantics for later passes; it should run only when that is desired.
- Study notes:
  - This is a canonical late-lowering cleanup pass, not a profitability-driven optimization.

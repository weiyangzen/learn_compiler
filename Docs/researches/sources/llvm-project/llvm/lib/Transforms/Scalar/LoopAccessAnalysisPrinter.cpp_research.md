# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopAccessAnalysisPrinter.cpp

Source group: `group-006675-bedaa6f82615`
Grouped report: `Docs/researches/groups/group-006675-bedaa6f82615_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopAccessAnalysisPrinter.cpp`
Purpose: tiny printer pass that materializes `LoopAccessAnalysis` results for every loop in a function and prints them to a stream.

Important symbols/configuration:
- `LoopAccessInfoPrinterPass::run(Function &, FunctionAnalysisManager &)`.
- Uses `AllowPartial` when calling `LAIs.getInfo(*L, AllowPartial).print(...)`.
- Iterates loops with `SmallPriorityWorklist<Loop *, 4>` plus `appendLoopsToWorklist`.

Dependencies:
- Reads `LoopAccessAnalysis` and `LoopAnalysis` from the function analysis manager.
- Depends on loop traversal utility in `Transforms/Utils/LoopUtils.h`.

Integration role:
- Pure analysis consumer/debugging aid; returns `PreservedAnalyses::all()`.
- Prints per-function header, then per-loop header block name and indented analysis dump.

Risks:
- Minimal implementation risk; main behavioral knob is `AllowPartial`, which affects how incomplete access-analysis info is reported.
- Output ordering depends on the priority worklist traversal supplied by `appendLoopsToWorklist`.

Study notes:
- Useful as the observable/debug surface for `LoopAccessAnalysis`; this file is mostly orchestration, not analysis logic.
- The key integration point is `LAIs.getInfo(*L, AllowPartial).print(OS, 4)`, so understanding the printed content requires reading the analysis implementation elsewhere.

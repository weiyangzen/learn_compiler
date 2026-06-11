# Research: sources/llvm-project/llvm/lib/Transforms/CFGuard/CMakeLists.txt

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/CFGuard/CMakeLists.txt`
- Purpose: builds the `LLVMCFGuard` component library from `CFGuard.cpp`.
- Important configuration: additional headers resolved from `llvm/Transforms`; depends on generated intrinsics (`intrinsics_gen`); links against `Core`, `Support`, and `TargetParser`.
- Integration role: registers CFGuard as its own transform library under `llvm/lib/Transforms`.
- Risks: link dependencies are intentionally narrow; if future CFGuard logic starts using analysis utilities or transform helpers, this file must be kept in sync.
- Study notes: this is the build-system entry that makes the pass available to the rest of LLVM.

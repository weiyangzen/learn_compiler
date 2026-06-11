# Research: sources/llvm-project/llvm/lib/Transforms/Utils/LowerIFunc.cpp

Source group: `group-006693-d69862c51cf6`
Grouped report: `Docs/researches/groups/group-006693-d69862c51cf6_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerIFunc.cpp`
Purpose: replaces uses of ELF ifuncs by lowering them via a global-ctor-based helper path.

Important symbols/configuration:
- `LowerIFuncPass::run` is minimal: early-exits if the module has no ifuncs, otherwise calls `lowerGlobalIFuncUsersAsGlobalCtor(M, {})` and invalidates all analyses.

Dependencies:
- `ModuleUtils.h` for the actual lowering helper; this file is just the pass entry point.

Integration role:
- Thin adapter exposing ifunc lowering as a pass in the utils library.

Risks:
- Almost all semantics live in the external helper, so this file itself documents little beyond pass-level invalidation policy.
- Since it returns `PreservedAnalyses::none()` on any lowering, callers should expect broad module changes.

Study notes:
- Treat this as a dispatch shim, not the implementation of the lowering algorithm.

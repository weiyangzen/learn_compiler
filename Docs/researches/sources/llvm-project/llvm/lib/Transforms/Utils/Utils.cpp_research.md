# Research: sources/llvm-project/llvm/lib/Transforms/Utils/Utils.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/Utils.cpp`
Purpose: central initialization hook for passes in the `TransformUtils` library.

Important symbols/configuration:
- `initializeTransformUtils(PassRegistry&)` registers a specific set of legacy passes, including:
  - `BreakCriticalEdges`
  - `CanonicalizeFreezeInLoops`
  - `LCSSAWrapperPass`
  - `LoopSimplify`
  - lowering/promote passes
  - `FixIrreducible`
  - `UnifyLoopExitsLegacyPass`

Dependencies:
- Pass registry/init APIs from `InitializePasses.h` and `PassRegistry.h`.

Integration role:
- Library-level registration entry point for legacy pass infrastructure.

Risks:
- Only passes explicitly listed here are initialized.
- This file says nothing about new-PM registration.

Study notes:
- Useful mainly when tracing legacy pass availability/link-time initialization.

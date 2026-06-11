# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroInternal.h

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroInternal.h`
- Purpose: internal declarations shared across coroutine transform implementation files.
- Important symbols: intrinsic/query helpers `isSuspendBlock`, `declaresAnyIntrinsic`, `declaresIntrinsics`, memory helpers `elideCoroFree`, `suppressCoroAllocs`, debug helper `salvageDebugInfo`, utility base `LowererBase`, plus `normalizeCoroutine` and `createMustTailCall`.
- Dependencies: `TargetTransformInfo`, `IRBuilder`, coroutine instruction and shape abstractions.
- Integration role: defines the small internal API surface tying together early lowering, frame building, split, cleanup, and support utilities.
- Risks: because this is internal-only glue, declaration/definition drift across the coroutine sources would break compilation quickly.
- Study notes: useful as a dependency map; many higher-level coroutine files only expose their relationship through these declarations.

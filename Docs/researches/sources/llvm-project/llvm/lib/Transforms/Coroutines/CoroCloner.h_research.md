# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroCloner.h

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroCloner.h`
- Purpose: declares the cloning helpers used to split a normalized coroutine into resume/unwind/cleanup/continuation functions.
- Important symbols: `coro::CloneKind`, `BaseCloner`, `SwitchCloner`, `createClone`, `replaceEntryBlock`, `deriveNewFramePointer`, `replaceCoroSuspends`, `replaceCoroEnds`, `salvageDebugInfo`, `handleFinalSuspend`.
- Dependencies: coroutine ABI/shape/instruction abstractions, `IRBuilder`, `ValueToValueMapTy`, `TargetTransformInfo`, `TimeTraceScope`.
- Integration role: abstraction boundary between shape/frame analysis and actual function outlining. `BaseCloner` handles common cloning/remapping mechanics; `SwitchCloner` specializes switch ABI behavior.
- Risks: stateful members like `VMap`, `NewFramePtr`, and `ActiveSuspend` are central to correctness; mismatched ABI assumptions would surface late. `isSwitchDestroyFunction` encodes behavior branches by enum and must stay consistent with clone kinds used by `CoroSplit`.
- Study notes: header shows the split architecture cleanly: common cloning logic plus ABI-specific entry/exit handling.

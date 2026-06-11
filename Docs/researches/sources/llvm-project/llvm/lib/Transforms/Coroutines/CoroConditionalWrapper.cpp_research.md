# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroConditionalWrapper.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroConditionalWrapper.cpp`
- Purpose: lightweight module-pass wrapper that only runs an embedded pass manager when the module declares any coroutine intrinsic.
- Important symbols: `CoroConditionalWrapper::run`, `printPipeline`.
- Dependencies: `coro::declaresAnyIntrinsic`.
- Integration role: pipeline convenience wrapper to avoid paying coroutine-pass costs on modules with no coroutine IR.
- Risks: gate only checks non-overloaded coroutine intrinsics declared in the module, so behavior depends on what `declaresAnyIntrinsic` considers visible.
- Study notes: printed pipeline name is `coro-cond(...)`, which is how this wrapper appears in textual pass pipelines.

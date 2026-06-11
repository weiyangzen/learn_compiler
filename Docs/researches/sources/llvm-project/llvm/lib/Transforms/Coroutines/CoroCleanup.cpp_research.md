# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroCleanup.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroCleanup.cpp`
- Purpose: late module pass that erases or lowers leftover coroutine intrinsics after main coroutine transformations.
- Important symbols: `Lowerer::lower`, `lowerCoroNoop`, `lowerSubFn`, `NoopCoroElider`, `declaresCoroCleanupIntrinsics`, `CoroCleanupPass::run`.
- Behavior: replaces many intrinsics with constants or passthrough operands (`coro_begin`, `coro_free`, `coro_alloc`, `coro_id*`, `coro_async_resume`). `coro_noop` is lowered to a lazily-created constant frame holding an internal fastcc no-op resume/destroy function, and resume/destroy uses of that noop frame are aggressively erased.
- Dependencies: `CoroInternal.h`, `PtrUseVisitor`, debug info builder, `SimplifyCFGPass`, dead-instruction deletion helpers.
- Integration role: cleanup/finalization stage after splitting/lowering, removing coroutine-specific IR constructs before general backend/codegen.
- Risks: `coro_async_size_replace` mutates constants by replacing uses of a target constant struct with a newly built struct when size mismatches; this is subtle constant-graph surgery. `NoopCoroElider` rewrites invokes into branches and updates EH predecessors, so malformed EH CFG would be fragile here.
- Study notes: the pass runs `SimplifyCFG` only on functions that changed, and invalidates function analyses manually before doing so.

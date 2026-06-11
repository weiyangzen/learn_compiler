# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/Coroutines.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/Coroutines.cpp`
- Purpose: common coroutine infrastructure file providing shared utilities, `Shape` analysis, ABI initialization, intrinsic declaration checks, and well-formedness validation for coroutine intrinsics.
- Important symbols: `LowererBase::makeSubFnCall`, `declaresAnyIntrinsic`, `declaresIntrinsics`, `elideCoroFree`, `suppressCoroAllocs`, `Shape::analyze`, `Shape::invalidateCoroutine`, `Shape::cleanCoroutine`, `Shape::emitAlloc`, `Shape::emitDealloc`, `SwitchABI::init`, `AnyRetconABI::init`, intrinsic `checkWellFormed` methods.
- Behavior: `Shape::analyze` scans a function for coroutine intrinsics, records suspends/ends/frame ops, determines ABI from the `coro.id` flavor, and initializes ABI-specific lowering metadata. Validation functions enforce frontend/IR invariants for retcon and async intrinsics.
- Dependencies: coroutine ABI/shape/instruction classes, LLVM intrinsic lookup, call graph, local CFG utilities.
- Integration role: foundational library code consumed by all coroutine passes. Most other coroutine sources assume `Shape` has already classified the coroutine correctly and that intrinsic forms are valid.
- Risks: `declaresIntrinsics` only works for non-overloaded intrinsics; callers must understand that limitation. `Shape::analyze` and ABI `init` routines report fatal errors on malformed IR, so frontend bugs become hard pass failures here.
- Study notes: this file is the best place to understand the coroutine model LLVM expects before reading the heavier frame/split logic.

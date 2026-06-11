# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroElide.cpp

Source group: `group-006642-753262ed83ee`
Grouped report: `Docs/researches/groups/group-006642-753262ed83ee_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/CoroElide.cpp`
- Purpose: function pass that elides heap allocation of post-split coroutine frames when lifetime/escape analysis proves stack allocation is safe.
- Important symbols: `FunctionElideInfo`, `CoroIdElider`, `lifetimeEligibleForElide`, `canCoroBeginEscape`, `elideHeapAllocations`, `attemptElide`; statistic `NumOfCoroElided`.
- Behavior: scans post-split `coro.id`s in a function, devirtualizes `coro.subfn.addr` to constants from the `coro.info` resumer array, decides whether cleanup can replace destroy, and if eligible suppresses `coro.alloc`, creates an entry-block alloca for the frame, replaces `coro.begin`, and removes tail-call markings that would become invalid with stack-resident frame storage.
- Dependencies: alias analysis, dominator tree, optimization remarks, instruction simplification, debug-only log file support.
- Integration role: caller-side optimization after `CoroSplit` has produced split subfunctions and populated `coro.info`.
- Risks: lifetime proof is intentionally conservative and path-insensitive in places. It special-cases switches produced by `coro.suspend`; unusual CFG shapes or non-direct `coro.subfn.addr` uses reduce optimization or could expose hidden assumptions. `getFrameLayout` depends on resume function parameter attributes being present.
- Study notes: important distinction from annotation elision: this pass operates on already post-split IR and can change destroy target to cleanup even when full frame elision is not possible.

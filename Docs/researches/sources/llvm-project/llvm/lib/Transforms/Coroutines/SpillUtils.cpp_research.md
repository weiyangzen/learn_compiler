# Research: sources/llvm-project/llvm/lib/Transforms/Coroutines/SpillUtils.cpp

Source group: `group-006643-4b513e4be458`
Grouped report: `Docs/researches/groups/group-006643-4b513e4be458_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/SpillUtils.cpp`
- Purpose: identifies values/allocas that must survive suspension, rewrites special coroutine allocas, and computes legal spill insertion points.
- Important symbols: `isLocalAlloca()` uses CFG reachability to detect allocas bounded before suspend; `lowerNonLocalAlloca()` converts `coro.alloca.alloc` to runtime allocation/deallocation; `AllocaUseVisitor` tracks aliases, escapes, writes-before-`coro.begin`, and whether an alloca must move to the frame; `collectSpills*` routines populate `SpillInfo`; `getSpillInsertionPt()` handles awkward CFG/EH placement cases.
- Dependencies/integration: tightly coupled to coroutine IR (`CoroAllocaAllocInst`, `CoroBeginInst`, suspend/end intrinsics), dominator info, CFG utilities, and `SuspendCrossingInfo`; feeds the coroutine frame-layout/lowering passes with spill and frame-alloca facts.
- Risks: alias recreation before/after `coro.begin` only supports known constant offsets and calls `report_fatal_error` on unknown offsets; lifetime-start-based reasoning is disabled for some ABIs due to infinite-loop issues; EH/catchswitch insertion logic is structurally delicate.
- Study notes: `AllocaUseVisitor` is the dense part worth tracing first; it answers three separate questions at once: frame residency, pre-begin writes needing copy-in, and alias rebuilding after `coro.begin`.

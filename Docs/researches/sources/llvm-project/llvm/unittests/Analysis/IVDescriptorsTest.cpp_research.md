# Research: sources/llvm-project/llvm/unittests/Analysis/IVDescriptorsTest.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/IVDescriptorsTest.cpp`
Purpose: validates induction and reduction recognition in `IVDescriptors`, especially `InductionDescriptor::isInductionPHI` and `RecurrenceDescriptor::isReductionPHI`.

Important symbols/configuration:
- `runWithLoopInfoAndSE` constructs `TargetLibraryInfo`, `AssumptionCache`, `DominatorTree`, `LoopInfo`, and `ScalarEvolution` before invoking a callback.
- `parseIR` centralizes assembly parsing with error printing.
- Tests cover integer induction with a single latch, pointer-to-int corner cases, FP min/max reductions, unsupported “find last” style PHIs, and reduction detection without passing SCEV.

Dependencies:
- Analysis stack: `LoopInfo`, `ScalarEvolution`, `TargetLibraryInfo`, `AssumptionCache`, `DominatorTree`.
- `llvm/Analysis/IVDescriptors.h` supplies the descriptors under test.
- Synthetic loop IR is used instead of full pass pipelines.

Integration role:
- Guards analysis behavior relied on by vectorization/loop transforms that classify inductions and reductions.
- Verifies that descriptor APIs are robust not just for canonical loops, but also for awkward CFG and operand-shape cases.

Risks:
- Block/header lookup is iterator-position based (`++FI`, repeated increments), so IR reordering in snippets would silently invalidate setup.
- The tests mostly assert classification outcomes, not detailed descriptor payloads beyond a few fields.
- `InvariantStoreNoSCEV` is specifically a crash-regression test; it documents unsupported behavior more than positive functionality.

Study notes:
- FP min/max recognition here is pattern-based on `fcmp` + `select`.
- The “unsupported find last” example is a useful reference for reduction patterns LLVM intentionally rejects.
- `LoopWithPtrToInt` signals prior fragility around SCEV step typing.

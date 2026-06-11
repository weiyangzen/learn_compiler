# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/PlaceSafepoints.cpp

Source group: `group-006681-c30603f55418`
Grouped report: `Docs/researches/groups/group-006681-c30603f55418_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/PlaceSafepoints.cpp`
- Purpose: choose and insert GC safepoint poll locations in functions that opt into supported GC modes, primarily at loop backedges and near function entry, while also tracking parseable runtime calls introduced by poll expansion.
- Important symbols/config: `PlaceBackedgeSafepointsLegacyPass`, `PlaceSafepointsPass::runImpl`, `containsUnconditionalCallSafepoint`, `mustBeFiniteCountedLoop`, `findLocationForEntrySafepoint`, `InsertSafepointPoll`, and hidden flags `spp-all-backedges`, `spp-counted-loop-trip-width`, `spp-split-backedge`, `spp-no-entry`, `spp-no-call`, `spp-no-backedge`.
- Backedge policy: a loop latch gets a poll unless policy says to skip it because the loop is provably finite by `ScalarEvolution` bounds or already has an unconditional call that itself needs a statepoint on every iteration. Locations are collected, stabilized by block-name sort, deduplicated, then either split at the edge or at the latch depending on `SplitBackedge`.
- Entry policy: `findLocationForEntrySafepoint` walks the initial straight-line path from the entry block and places the poll as late as possible before a “real” call that may need a safepoint, while ignoring most intrinsics that do not imply unbounded stack growth or suspension requirements.
- Poll insertion: `InsertSafepointPoll` inserts a call to the runtime helper `gc.safepoint_poll`, immediately inlines it, scans the newly inlined region for calls, and returns those runtime calls in `ParsePointsNeeded` if they themselves need statepoints.
- Dependencies: `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `TargetLibraryInfo`, CFG utilities like `SplitEdge` and `removeUnreachableBlocks`, inlining support (`InlineFunction`), and GC/statepoint IR types.
- Integration role: this is the placement phase before later GC rewriting makes relocation/liveness explicit. In the visible code it filters functions by `F.hasGC()` and only rewrites `"statepoint-example"` and `"coreclr"` GC strategies.
- Risks/study notes: correctness depends on cleaning unreachable blocks first, because dominance/reachability are assumed sane afterward. The visible code only records parse-point calls from inserted polls; no later statepoint wrapping logic is shown in this prompt, so study this file together with the downstream GC rewrite pass before reasoning about end-to-end semantics.

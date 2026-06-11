# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/TailRecursionElimination.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/TailRecursionElimination.cpp`
- Purpose: turns eligible self-tail-calls into loops, optionally introducing accumulator PHIs for associative/commutative post-call operations, and marks more calls as tail-call candidates when stack-frame use looks safe.
- Important symbols: `markTails()` does escape analysis over allocas/byval args using `AllocaDerivedValueTracker`; `TailRecursionEliminator` performs the rewrite; `findTRECandidate()` finds a self-call immediately before a return; `createTailRecurseLoopHeader()` creates the synthetic entry/loop header and argument PHIs; `eliminateCall()` rewrites one recursive tail call; `cleanupAndFinalize()` simplifies PHIs and final return handling.
- Configuration: hidden `tre-disable-entrycount-recompute` can disable entry-count recomputation; entry-count/BFI adjustment is only done in the new PM path when analysis is available and enabled.
- Dependencies: uses `TTI` for “lowered to call” checks, `AA` for motion legality, `ORE` for remarks, `DomTreeUpdater`, optional `BFI`, and function/argument attributes like `byval`, `readonly`, `disable-tail-calls`.
- Integration role: legacy and new PM function passes; preserves dom/postdom trees when updated through `DomTreeUpdater`.
- Risks: only static allocas are supported; transformation is limited to calls immediately preceding returns except trivial movable instructions; byval handling mutates function parameter attrs; accumulator mode assumes strict associativity/commutativity and identity availability.
- Study notes: separate the pass mentally into two phases: `markTails()` broadens tail-call markings, then `TailRecursionEliminator` converts true self-recursive tail sites into a loop with argument/return state PHIs.

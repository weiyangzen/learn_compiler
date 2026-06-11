# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp

Source group: `group-006674-a83a1ae2982a`
Grouped report: `Docs/researches/groups/group-006674-a83a1ae2982a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InductiveRangeCheckElimination.cpp`

- **Purpose:** IRCE splits a loop into subranges so a “middle” constrained loop executes only where inductive range checks are provably redundant.
- **Important symbols/configuration:** Hidden flags drive profitability and legality: `LoopSizeCutoff`, `MinEliminatedChecks`, `SkipProfitabilityChecks`, `AllowUnsignedLatchCondition`, `AllowNarrowLatchCondition`, `MaxTypeSizeForOverflowCheck`, plus debug-print toggles.
- **Key implementation pieces:**
  - `InductiveRangeCheck` models one check with `Begin`, `Step`, `End`, and the exact `Use` to fold later.
  - Parsing is limited but structured: `parseRangeCheckICmp()`, `parseIvAgaisntLimit()`, `reassociateSubLHS()`, and recursive `extractRangeChecksFromCond()` over `and` trees.
  - Safe-region computation happens in `computeSafeIterationSpace()`, including overflow-aware/scaled boundaries.
  - `calculateSubRanges()` intersects the safe range with the loop’s iteration space and prepares `LoopConstrainer::SubRanges`.
  - Driver `InductiveRangeCheckElimination::run()` estimates trip count, gathers checks, intersects ranges, then delegates CFG cloning/splitting to `LoopConstrainer`.
- **Dependencies/integration:** Depends on `ScalarEvolution`, `LoopStructure::parseLoopStructure`, `LoopConstrainer`, `LoopInfo`, `DominatorTree`, and BPI/BFI for profitability. The function pass pre-normalizes loops with `simplifyLoop()` and `formLCSSARecursively()`, then processes loops via a priority worklist and adds newly created loops back.
- **Risks/constraints:** Pattern support is selective: integer IV checks, mostly `icmp`-based, mostly `and`-composed, no general arithmetic reassociation beyond supported subtraction forms. Overflow logic is intricate; when compile-time proof fails it widens expressions and relies on runtime-style guarding encoded in SCEVs. Profitability is heuristic.
- **Study notes:** The pass is best understood as “recognize safe IV interval -> constrain loop -> fold original check use to true”. `LoopConstrainer` does the structural heavy lifting; this file mostly proves legality.

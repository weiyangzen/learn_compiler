# Research: sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineNegator.cpp

Source group: `group-006658-e2e85f75c0b9`
Grouped report: `Docs/researches/groups/group-006658-e2e85f75c0b9_research.md`

## `sources/llvm-project/llvm/lib/Transforms/InstCombine/InstCombineNegator.cpp`
- Purpose: implements `Negator`, a specialized utility for sinking integer negation (`0 - X`) into expression trees when that does not increase instruction count and remains semantically safe.
- Important symbols:
  - `Negator::Negate(...)` is the public entrypoint used by InstCombine transforms such as multiply canonicalization.
  - `visitImpl` contains the rewrite rules: direct negation of constants, `sub`, `add`, disjoint `or`, `mul`, `freeze`, `phi`, `select`, vector element ops, shifts, casts, some compares/intrinsics, and special cases like sign-bit smears.
  - `negate(...)` adds memoization with `NegationsCache` and cycle detection in debug builds.
  - `run(...)` either returns `(new instructions, negated root)` or erases speculative instructions on failure.
- Configuration and stats:
  - Command-line options `instcombine-negator-enabled` and `instcombine-negator-max-depth`.
  - Extensive `STATISTIC` counters measure attempts, successes, depth, cache hits, values visited, and instructions created.
  - `DEBUG_COUNTER(NegatorCounter, ...)` allows controlled enabling for debugging/reduction.
- Dependencies: uses `IRBuilder` with `TargetFolder`, `DominatorTree`, `ValueTracking` (`isKnownNegation`, etc.), `PatternMatch`, and InstCombiner complexity ordering. The builder callback captures newly created instructions in def-use order for later insertion into the main combiner worklist.
- Integration role:
  - This is not a standalone pass; it is an internal sub-algorithm invoked when another fold benefits from turning `-(expr)` into an equivalent cheaper/more canonical form inside `expr`.
  - It preserves InstCombine workflow by building instructions off to the side, then handing them back so `InstCombinerImpl` can insert and reprocess them.
- Risks:
  - Depth-first recursive search is bounded but still potentially expensive; hence explicit max-depth control and stats.
  - Profitability is tightly constrained by `hasOneUse` and `IsTrulyNegation` to avoid instruction count growth.
  - Correctness depends on poison/overflow details; e.g. special handling for `nsw`, dropping poison-generating flags when swapping select arms, avoiding induction-variable PHI cycles, and refusing expensive/division-heavy rewrites in some cases.
- Study notes: this file is a good example of LLVM’s “speculate, validate, then commit” style. Focus on the distinction between “true negation root” (`sub 0, X`) versus internal recursive negations, because that controls how aggressively the sinker may rewrite partially.

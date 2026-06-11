# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp`
Purpose: late GPU-oriented pass that merges chains of scalar loads/stores on sequential addresses into vector loads/stores, with masked/gap-filled variants when profitable/legal.

Important symbols/configuration:
- Pass-level statistics: `NumVectorInstructions`, `NumScalarsVectorized`.
- `EqClassKey` groups accesses by underlying object, address space, scalar element width, and load/store kind.
- `ChainElem` / `Chain` represent accesses with known constant offsets from a leader; helpers sort by BB order or offset order.
- `Vectorizer` owns pass state (`AA`, `AC`, `DT`, `SE`, `TTI`, `DL`, `IRBuilder`, erasure tracking, extra synthesized elements).
- `run` partitions BBs into “pseudo-BBs” separated by instructions not guaranteed to transfer control to successors.
- `collectEquivalenceClasses` filters legal/simple load-store candidates and groups them.
- `mergeEquivalenceClasses` can merge groups whose underlying objects differ by one indirection level.
- `gatherChains` finds constant-offset chains using SCEV-backed offset discovery with MRU throttling (`MaxChainsToTry = 64`) to limit quadratic behavior.
- `splitChainByMayAliasInstrs`, `splitChainByContiguity`, `splitChainByAlignment` progressively refine chains to safe/legal vectorizable segments.
- `vectorizeChain` builds aligned or masked vector loads/stores, extracts/inserts scalar pieces, propagates metadata, and schedules old scalars for deletion.
- Gap handling:
  - `createExtraElementAfter` synthesizes extra loads/stores/GEPs.
  - `createMaskForExtraElements` produces constant masks so extra elements can be masked off.
  - `deleteExtraElements` cleans up unused synthetic operations.
- Offset analysis:
  - `getConstantOffset`, `getConstantOffsetComplexAddrs`, `getConstantOffsetSelects` use constant-offset stripping, SCEV, nowrap-pattern matching, known-bits reasoning, and limited select recursion (`MaxDepth = 3`).

Dependencies:
- Analyses: `AliasAnalysis`, `AssumptionCache`, `ScalarEvolution`, `DominatorTree`, `TargetTransformInfo`.
- IR utilities: `getUnderlyingObject`, `RecursivelyDeleteTriviallyDeadInstructions`, masked load/store builder APIs.
- Legacy and new pass managers are both supported.

Integration role:
- Specialized vectorizer for memory-access coalescing, especially effective on GPU targets where vector loads map well to scalar-register hardware behavior.

Risks:
- Heuristic-heavy: profitability/legality depends on TTI answers, alignment, register width, masked-load/store support, and several conservative gap-fill rules.
- The pass mutates IR aggressively and temporarily introduces synthetic loads/stores and GEPs that must be cleaned up correctly.
- Many paths assume power-of-two scalar element sizes and simple direct-branch CFG regions.
- Alias safety is local to pseudo-BBs and uses motion checks rather than full scheduling.

Study notes:
- Best way to read it is pipeline order: `run` -> `collectEquivalenceClasses` -> `gatherChains` -> split phases -> `vectorizeChain`.
- Distinguish two separate “artificial extension” mechanisms:
  - fill gaps in contiguous memory,
  - extend short non-power-of-two chains to legal masked vector widths.
- The core target contract lives in TTI queries: legality and speed drive most filtering.

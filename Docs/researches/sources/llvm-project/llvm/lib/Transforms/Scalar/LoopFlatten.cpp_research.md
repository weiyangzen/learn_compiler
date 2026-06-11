# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/LoopFlatten.cpp

Source group: `group-006676-66a478ce4095`
Grouped report: `Docs/researches/groups/group-006676-66a478ce4095_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/LoopFlatten.cpp`
- Purpose: loop-nest pass that flattens a canonical 2-level nested loop pair into a single loop with trip count `outer * inner`, when IV uses are linear and overflow/profitability conditions hold.
- Important symbols/configuration:
  - CLI knobs: `loop-flatten-cost-threshold`, `loop-flatten-assume-no-overflow`, `loop-flatten-widen-iv`, `loop-flatten-version-loops`.
  - `FlattenInfo`: central bookkeeping for the outer/inner loops, induction phis, trip counts, linear IV uses, branch/increment instructions, PHIs to rewrite, widening state, and computed new trip count.
  - `findLoopComponents` / `verifyTripCount`: require canonical simple loops, identify induction phi/increment/latch compare, and cross-check compare RHS against SCEV trip count.
  - `checkPHIs`, `checkOuterLoopInsts`, `checkIVUsers`: legality/profitability checks for cross-loop carried PHIs, extra outer-loop work that would be repeated, and IV uses restricted to `outer*innerTrip + inner`-style linearization.
  - `checkOverflow`: proves `outerTrip * innerTrip` safe via range reasoning or UB-implying inbounds GEP usage; otherwise requests versioning.
  - `CanWidenIV`: tries to widen both IVs to the largest legal int type via `createWideIV`, then re-runs legality.
  - `DoFlattenLoopPair`: mutates CFG/phis, multiplies trip counts, removes inner backedge, rewrites linear IV uses to the flattened IV / GEP, deletes inner loop from `LoopInfo`.
- Dependencies:
  - `ScalarEvolution`, `LoopInfo`, `DominatorTree`, `AssumptionCache`, `TargetTransformInfo`.
  - Optional `MemorySSAUpdater`.
  - Uses `LoopVersioning` only for overflow-guarded cloning, not alias checks.
  - `LoopAccessInfoManager` is instantiated to provide data needed by `LoopVersioning`.
- Integration role: structural transform to linearize nested iteration spaces, often exposing better vectorization/cache behavior and removing inner-loop control overhead.
- Risks/limitations:
  - Very strict form: canonical, simple, latch-exit loops; two-level nests only.
  - Rejects non-linear IV uses because reconstructing original IVs with div/mod is deemed unprofitable.
  - Widening may change code even if flattening later does not occur; the source comments call this out.
  - Overflow handling depends on legality/profitability of inserted runtime checks and legal integer widths.
  - PHI validation is conservative and depends on LCSSA-shaped inner/outer carried dependencies.
- Study notes:
  - Understand `FlattenInfo::matchLinearIVUser` first; it defines what “flattenable” IV use means.
  - The pass is intentionally mixed pattern-matching + SCEV, not pure SCEV rewriting.
  - `DoFlattenLoopPair` mostly preserves the outer loop and destroys the inner loop by turning its latch exit into an unconditional branch.

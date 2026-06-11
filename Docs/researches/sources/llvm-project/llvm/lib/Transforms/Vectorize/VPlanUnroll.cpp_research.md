# Research: sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUnroll.cpp

Source group: `group-006703-8febe1c517d3`
Grouped report: `Docs/researches/groups/group-006703-8febe1c517d3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/VPlanUnroll.cpp`
- **Purpose:** Implements two structural transformations on VPlan: explicit unrolling by unroll factor (`UF`) and scalar/lane replication by vector factor (`VF`).
- **Important symbols:**
  - `UnrollState` owns the unrolling state: `Plan`, `UF`, `VPTypeAnalysis`, `ToSkip`, and `VPV2Parts` mapping original `VPValue`s to per-part clones.
  - Core helpers: `unrollReplicateRegionByUF`, `unrollRecipeByUF`, `unrollHeaderPHIByUF`, `unrollWidenInductionByUF`, `addStartIndexForScalarSteps`.
  - Public entrypoints: `VPlanTransforms::unrollByUF` and `VPlanTransforms::replicateByVF`.
- **How unrolling works:**
  - Part 0 keeps original recipes; parts `1..UF-1` are cloned.
  - Operand remapping is explicit and per-part via `getValueForPart` / `remapOperands`.
  - Header phis are specialized: first-order recurrences are mostly preserved, widened inductions synthesize per-part step recipes, ordered reductions are handled specially.
  - Cleanup removes redundant `CanonicalIVIncrementForPart` recipes and materializes `UF` as a constant use.
- **How VF replication works:**
  - Non-region recipes are cloned lane-by-lane with `cloneForLane`, inserting `extractelement` or scalar equivalents as needed.
  - Replicate regions are dissolved into explicit per-lane CFG with `dissolveReplicateRegion`; scalar VF is a special cheap path.
  - Per-lane scalar phis can be reassembled into vector form through temporary `BuildVector` / `BuildStructVector`, then folded into widen-phi plus `insertelement` chains.
- **Dependencies/integration:** Uses `VPBuilder`, `VPBlockUtils`, pattern matching (`VPlanPatternMatch`), `VPTypeAnalysis`, and utilities from `VPlanTransforms`/`VPlanUtils`. It is a mid-pipeline structural rewrite that assumes VPlan invariants already hold.
- **Risks/study notes:**
  - Many transforms are pattern- and invariant-driven; incorrect operand remapping would silently corrupt def-use chains.
  - Replicate-region dissolution explicitly rejects scalable VFs.
  - Several cases rely on narrow semantic assumptions, e.g. invariant-address stores only needing the last part, or users that consume only first lane/part.

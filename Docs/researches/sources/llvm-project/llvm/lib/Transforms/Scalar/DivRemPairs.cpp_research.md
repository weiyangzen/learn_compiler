# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/DivRemPairs.cpp

Source group: `group-006672-98599e678f8f`
Grouped report: `Docs/researches/groups/group-006672-98599e678f8f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/DivRemPairs.cpp`
- Purpose: finds matching integer `div`/`rem` pairs and either hoists them together for backend div-rem fusion, recomposes expanded remainder forms back into `urem`/`srem`, or decomposes remainder into `X - ((X / Y) * Y)` when the target lacks a fused div-rem op.
- Important symbols/config: `matchExpandedRem()` recognizes expanded remainder IR; `DivRemPairWorklistEntry` tracks stable pair members across RAUW; `getWorklist()` builds matching div/rem pairs keyed by `DivRemMapKey`; `optimizeDivRem()` performs recomposition, hoisting, or decomposition. `DRPCounter` gates transformations; stats distinguish pairs, hoists, recompositions, decompositions.
- Dependencies: relies on `TargetTransformInfo::hasDivRemOp`, `DominatorTree`, pattern matching, and `BypassSlowDivision`-adjacent infrastructure only indirectly through include set. It manipulates plain arithmetic IR and does not update CFG analyses.
- Integration role: standalone scalar cleanup/codegen-prep pass under the new PM via `DivRemPairsPass::run`. It is a middle-end normalization pass aimed at exposing backend-friendly patterns or removing target-unfriendly remainder ops.
- Risks: decomposition must preserve poison/undef semantics, so it explicitly drops poison-generating flags on the reused div and inserts `freeze` for possibly-undef operands. Hoisting is limited to carefully checked CFG shapes; profitability without a hardware div-rem op is intentionally narrow.
- Study notes: the central decision tree is `HasDivRemOp` plus dominance relation. The interesting semantic detail is that “remainder” may arrive already expanded, so the pass handles both canonical and deconstructed forms.

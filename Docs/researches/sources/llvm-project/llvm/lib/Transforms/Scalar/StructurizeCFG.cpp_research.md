# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/StructurizeCFG.cpp

Source group: `group-006686-c9264218e702`
Grouped report: `Docs/researches/groups/group-006686-c9264218e702_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/StructurizeCFG.cpp`
- Purpose: rewrites a region CFG into structured `if/then/else` and loop forms by inserting `"Flow"` blocks, rebuilding branch conditions, and repairing PHIs/SSA after rewiring.
- Important symbols: `StructurizeCFG` owns the transformation state; `orderNodes()` topologically orders region nodes with SCC handling; `collectInfos()` gathers forward/back-edge predicates; `createFlow()` rewires CFG skeleton; `insertConditions()` fills placeholder branch conditions via `SSAUpdaterBulk`; `setPhiValues()`, `simplifyHoistedPhis()`, `simplifyAffectedPhis()`, and `rebuildSSA()` repair SSA.
- Configuration: hidden flags `structurizecfg-skip-uniform-regions` and `structurizecfg-relaxed-uniform-regions`; `makeUniformRegion()` may skip structurization and instead annotate direct-child terminators with `"structurizecfg.uniform"` metadata.
- Dependencies: heavily tied to `RegionInfo`, `DominatorTree`, `TargetTransformInfo`, `UniformityInfo`, `SSAUpdater`, and branch weight metadata helpers. It assumes branch-like terminators in several places and explicitly refuses top-level regions and `callbr` entries.
- Integration role: exposed as both legacy `RegionPass` and new PM `Function` pass; traverses regions bottom-up (`addRegionIntoQueue`) so subregions can be handled before parents.
- Risks: many correctness-sensitive invariants around PHI deletion/reinsertion, dominance updates, and loop backedge detection; several paths assume simple branch terminators; `hoistZeroCostElseBlockPhiValues()` only handles a narrow if/else shape because later PHI repair depends on it.
- Study notes: follow the pipeline in order: `orderNodes -> collectInfos -> createFlow -> insertConditions -> setPhiValues -> simplify/rebuild`. The helper types (`PredMap`, `DeletedPhis`, `AddedPhis`, `HoistedValues`) are the key state carriers.

# Research: sources/llvm-project/llvm/lib/Transforms/IPO/HotColdSplitting.cpp

Source group: `group-006647-40338ab1c37f`
Grouped report: `Docs/researches/groups/group-006647-40338ab1c37f_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/HotColdSplitting.cpp`
- Purpose: outlines cold basic-block regions into separate functions to improve code locality. It can also mark inherently cold functions/outlined fragments as `cold` and `minsize`.
- Important symbols/configuration:
  - Hidden knobs: `hot-cold-static-analysis`, `hotcoldsplit-threshold`, `enable-cold-section`, `hotcoldsplit-cold-section-name`, `hotcoldsplit-max-params`, `hotcoldsplit-cold-probability-denom`.
  - Main methods are `HotColdSplitting::run`, `outlineColdRegions`, `extractColdRegion`, `isBasicBlockCold`, and `isSplittingBeneficial`.
  - `OutliningRegion` encapsulates region discovery around a cold “sink” block and can split it into single-entry subregions acceptable to `CodeExtractor`.
- Dependencies and analyses:
  - Uses `ProfileSummaryInfo`, optional `BlockFrequencyInfo`, `TargetTransformInfo`, `DominatorTree`, `PostDominatorTree`, `AssumptionCache`, `OptimizationRemarkEmitter`, and `CodeExtractor`.
  - Coldness comes from profile data when available, otherwise metadata/static heuristics (`unlikelyExecuted`, branch weights, EH/unreachable patterns).
- Integration role:
  - This is a module pass that iterates functions, skips declarations/optnone/unsafe cases, and either marks whole functions cold or extracts cold regions into new helper functions.
  - Extracted functions may inherit the original section or move into a dedicated cold section, and call sites may switch to `coldcc` if target policy allows it.
- Risks / correctness constraints visible in code:
  - Extraction safety is strict: no EH pads, no `invoke`, no `resume`, no block-address users, no token-typed instructions.
  - Profitability is approximate and code-size oriented: benefit sums non-terminator instruction costs; penalty models call overhead, parameter count, outputs, split exit phis, multi-exit dispatch, and a noreturn bonus.
  - Region selection avoids overlaps greedily; comments note this is not globally optimal but reduces bookkeeping/compile-time.
  - BFI/BPI are not preserved for extracted regions here; TODOs acknowledge analysis and layout limitations.
- Study notes:
  - Read the file as three layers: coldness classification, region construction (`OutliningRegion`), then extraction/profitability.
  - The postdom/dominance definition of a maximal cold region is the core algorithmic idea.
  - `CodeExtractor` is the actual lowering mechanism; this pass mostly decides “what region” and “is it worth it.”

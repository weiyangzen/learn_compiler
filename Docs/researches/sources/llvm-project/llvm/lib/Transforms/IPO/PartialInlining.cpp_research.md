# Research: sources/llvm-project/llvm/lib/Transforms/IPO/PartialInlining.cpp

Source group: `group-006652-462656c85d19`
Grouped report: `Docs/researches/groups/group-006652-462656c85d19_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/PartialInlining.cpp`
Purpose: module IPO pass that partially inlines functions by outlining cold or non-taken regions, then inlining the reduced clone into profitable callers. It supports two shapes: early-return/triangular CFG peeling and profile-driven cold multi-region outlining.

Important symbols/configuration:
- `PartialInlinerImpl` owns the transformation flow: `run`, `unswitchFunction`, `tryPartialInline`, `computeOutliningInfo`, `computeOutliningColdRegionsInfo`.
- `FunctionOutliningInfo` models single-region early-return style candidates; `FunctionOutliningMultiRegionInfo` models cold single-entry/single-exit regions.
- `FunctionCloner` speculatively clones the callee, rewrites all uses to the clone, outlines regions with `CodeExtractor`, and later restores or deletes artifacts in its destructor.
- Main tuning flags: `disable-partial-inlining`, `disable-mr-partial-inlining`, `max-num-inline-blocks`, `max-partial-inlining`, `min-region-size-ratio`, `cold-branch-ratio`, `min-block-execution`, `outline-region-freq-percent`, `pi-force-live-exit-outline`, `pi-mark-coldcc`, `skip-partial-inlining-cost-analysis`.

Dependencies:
- Heavy use of analysis infrastructure: `DominatorTree`, `LoopInfo`, `BranchProbabilityInfo`, `BlockFrequencyInfo`, `ProfileSummaryInfo`, `TargetTransformInfo`, `TargetLibraryInfo`, `AssumptionCache`.
- Uses `CloneFunction`, `CodeExtractor`, and `InlineFunction` for the actual structural edits.

Integration role:
- New-PM entrypoint is `PartialInlinerPass::run`, wiring function analyses from `FunctionAnalysisManagerModuleProxy`.
- The pass can recursively add newly outlined functions back to the worklist (`unswitchFunction` returns an extra `Function *`), so outlined leftovers may themselves be further peeled.

Risks:
- Profitability is heuristic and mixes size/runtime proxies (`computeBBInlineCost`, callsite cost, weighted outlined-call overhead); mis-tuned thresholds can over-outline or miss wins.
- Multi-region outlining currently rejects live exits unless `ForceLiveExit` is enabled.
- `FunctionCloner` temporarily rewrites all uses to the cloned function, so cleanup correctness depends on destructor paths and `IsFunctionInlined`.
- Some BFI logic is rebuilt locally when unavailable, and `getOutliningCallBBRelativeFreq` contains an explicit “hackery” clamp for stale pre-outline BFI.

Study notes:
- Read `computeOutliningInfo` first for the CFG shape expected by classic partial inlining.
- Then follow `unswitchFunction -> FunctionCloner::*Outlining -> tryPartialInline`.
- The stats split normal partial inlining (`NumPartialInlined`) from cold-region-based partial inlining (`NumColdOutlinePartialInlined`).

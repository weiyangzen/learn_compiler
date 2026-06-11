# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/ConstantHoisting.cpp

Source group: `group-006670-1527e9e33654`
Grouped report: `Docs/researches/groups/group-006670-1527e9e33654_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/ConstantHoisting.cpp`
- Purpose: hoists expensive integer constants, and optionally constant GEP expressions, to reduce repeated materialization cost and improve later code generation.
- Important symbols/configuration: hidden options `consthoist-with-block-frequency`, `consthoist-gep`, and `consthoist-min-num-to-rebase`; legacy pass wrapper plus `ConstantHoistingPass::runImpl`; statistics `NumConstantsHoisted` and `NumConstantsRebased`.
- Core logic: scans instructions for materialization-expensive constants using `TargetTransformInfo`, groups compatible constants, chooses a base constant, rebases nearby constants as offsets from that base, finds dominating insertion points (optionally frequency-aware), emits opaque base materializations via bitcasts, and rewrites users.
- Dependencies: `TargetTransformInfo`, `DominatorTree`, optional `BlockFrequencyInfo`, `ProfileSummaryInfo`, IR constant/GEP utilities, and local cleanup helpers.
- Integration role: available in both legacy and new PM forms; preserves CFG analyses when changed.
- Risks/study notes: profitability is target-sensitive and partly heuristic. Base selection changes under size-optimization mode, PHI/EH-pad insertion needs special handling, and rebasing only works for patterns the target can legally materialize or address.

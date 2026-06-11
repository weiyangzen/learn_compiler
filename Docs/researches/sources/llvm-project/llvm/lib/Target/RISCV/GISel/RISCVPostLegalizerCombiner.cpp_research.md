# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVPostLegalizerCombiner.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVPostLegalizerCombiner.cpp`
- Purpose: post-legalization combiner that preserves legality and performs late MIR simplifications.
- Important symbols: custom handwritten fold `matchFoldFPZeroStore` / `applyFoldFPZeroStore`; `RISCVPostLegalizerCombinerImpl`; generated rules from `RISCVGenPostLegalizeGICombiner.inc`.
- Dependencies: requires `TargetPassConfig`, `GISelValueTracking`, dominator tree, and GISel CSE. `CombinerHelper` is instantiated in post-legalize mode with MDT and legalizer info available.
- Integration role: runs only after legalization (`assert(hasLegalized())`). It enables optimization based on target opt level and skip-function checks, so this is the main legal MIR cleanup stage before instruction selection.
- Risks: the zero-store fold relies on substituting FP `+0.0` with integer zero in a store source, which is correct for bit-pattern zero but only after checking subtarget FP extension support and register type size. As with other generated combiners, legality preservation is mandatory.
- Study notes: the handwritten fold is the only visible semantic transform here and shows the style of late target-aware combines. Generated combiner rules likely handle the bulk of RVV/RV64 legality-preserving simplifications.

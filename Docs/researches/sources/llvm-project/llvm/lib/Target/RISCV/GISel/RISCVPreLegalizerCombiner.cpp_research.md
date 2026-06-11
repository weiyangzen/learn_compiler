# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVPreLegalizerCombiner.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVPreLegalizerCombiner.cpp`
- Purpose: main pre-legalizer combiner for optimized builds.
- Important symbols: `RISCVPreLegalizerCombinerImpl`, pass wrapper `RISCVPreLegalizerCombiner`, generated rules from `RISCVGenPreLegalizeGICombiner.inc`.
- Dependencies: `TargetPassConfig`, GISel CSE, value tracking, dominator tree, and legalizer info. `CombinerHelper` is built in pre-legalize mode.
- Integration role: first generic combine stage for RISC-V, before legalization. It explicitly enables CSE, single-pass observation, full DCE, and only one iteration to trade off compile time against exhaustive saturation.
- Risks: pre-legalize combines operate on illegal MIR, so patterns must avoid assuming final types/register classes. Single-pass mode plus `MaxIterations=1` means ordering effects matter more than in iterative combiners.
- Study notes: this file is mostly pass plumbing. The important behavioral knobs are `EnableFullDCE = true`, `ObserverLvl = SinglePass`, and generated rule use. Compare against the O0 combiner to see which analyses/optimizations are intentionally disabled there.

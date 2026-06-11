# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPreLegalizerCombiner.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPreLegalizerCombiner.cpp`
- Purpose: pre-legalizer GlobalISel combiner pass wrapper for SPIR-V, running generated combiner rules plus `SPIRVCombinerHelper` logic before legalization.
- Important symbols: `SPIRVPreLegalizerCombinerImpl`, generated includes from `SPIRVGenPreLegalizeGICombiner.inc`, `RuleConfig`, and `runOnMachineFunction`.
- Dependencies: `Combiner`, `CombinerInfo`, `GISelValueTracking`, `MachineDominatorTree`, `LegalizerInfo`, and SPIR-V-specific combiner helper code.
- Integration role: this pass is optimization/cleanup before legalization; it explicitly allows illegal ops and disables iterative fixed-point combining to limit compile-time.
- Risks: behavior is partly tablegen-generated and controlled by command-line rule selection. Since `EnableFullDCE` is false, dead instructions may survive for later passes intentionally.
- Study notes: analysis usage preserves CFG, GISel value tracking, and dominator tree, which is a clue that combines are expected to be local and structural rather than CFG-mutating.

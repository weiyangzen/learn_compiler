# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsPostLegalizerCombiner.cpp

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsPostLegalizerCombiner.cpp`
Wraps the generated GlobalISel post-legalizer combiner for MIPS, constructing `CombinerInfo`, wiring in `GISelValueTracking`, optional `MachineDominatorTree`, and `MipsLegalizerInfo`, then running the generated `MipsGenPostLegalizeGICombiner.inc` rules. Integration is standard GlobalISel pass-pipeline glue; risks are mostly outside this file in generated rules, but this layer is where opt-level gating, `hasFailedISel` short-circuiting, and command-line rule parsing are enforced.

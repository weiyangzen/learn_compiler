# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcmp.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/fcmp.s`
Broad comparison-matrix test for LSX FP compares, covering ordered/unordered, signaling/quiet, equality/ordering predicates across `.s` and `.d`. This is one of the denser opcode-table tests in the subset; risk is that it validates encoding selection, not result-mask semantics or NaN behavior.

# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid-xfail.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid-xfail.s`
Known-missing positive tracker for a wide set of intended-valid r2 instructions: paired-single, MSA-control-like mnemonics, EVA loads/stores, extra TLB ops, privileged moves, and other extensions. Its purpose is roadmap visibility rather than current correctness; risk is coarse-grained XPASS behavior.

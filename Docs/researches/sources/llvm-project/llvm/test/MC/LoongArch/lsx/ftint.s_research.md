# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/ftint.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ftint.s`
Large conversion test for FP-to-int instructions, including rounding modes, signed/unsigned targets, width changes, and split low/high lane forms (`vftintl`, `vftinth`, `vftintrnel`, etc.). This is one of the most valuable LSX MC files here because it exercises many closely related mnemonics and encoding families that can drift independently.

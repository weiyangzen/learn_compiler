# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/maddw.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/maddw.s`
Extensive widening multiply-add matrix, covering even/odd lane selection, signed/unsigned inputs, and mixed signedness suffixes like `vmaddwev.h.bu.b`. This file is dense but high-value because the mnemonic encodes lane parity, widening destination, and signedness, all of which must map correctly in the assembler tables.

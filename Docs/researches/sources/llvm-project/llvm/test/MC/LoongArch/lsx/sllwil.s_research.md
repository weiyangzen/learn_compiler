# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/sllwil.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/sllwil.s`
Covers widening left-shift-by-immediate instructions, signed and unsigned (`vsllwil.*`, `vsllwil.*u.*u`). Study note: the mnemonic simultaneously encodes sign extension, widening destination, and shift amount class.

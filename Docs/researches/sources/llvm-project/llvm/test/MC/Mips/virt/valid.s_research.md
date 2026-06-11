# Research: sources/llvm-project/llvm/test/MC/Mips/virt/valid.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/virt/valid.s`
Positive encoding test for regular MIPS VZ instructions. Important symbols are the instruction mnemonics themselves and their optional selector/immediate fields; risks are wrong default selector encoding or confusion between `mfgc0`/`mtgc0` and high-half variants.

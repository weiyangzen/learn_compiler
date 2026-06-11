# Research: sources/llvm-project/llvm/test/MC/Mips/set-mips0-directive.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-mips0-directive.s`
Tests `.set mips0` as “restore command-line/default ISA” after temporarily switching to other modes. The file proves that after changing to `mips32r6` or `mips3`, `.set mips0` re-enables the original `mips32r2` feature set so `rotr` remains valid but `mod`/`dadd` do not persist implicitly.

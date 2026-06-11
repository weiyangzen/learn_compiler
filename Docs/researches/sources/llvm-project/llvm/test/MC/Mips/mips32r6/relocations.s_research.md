# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/relocations.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/relocations.s`
Relocation and fixup test for r6 PC-relative syntax. It covers `addiupc/lapc/lwpc`, compact branches, `balc/bc`, `%pcrel_hi/%pcrel_lo`, and compact indirect jumps, checking both textual fixup kinds during assembly and final ELF relocation records via `llvm-readobj -r`. This file is ABI-relevant: regressions here would affect relocation semantics, not just parser sugar.

# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zmmul-invaild.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zmmul-invaild.s`
Negative `zmmul` test ensuring division/remainder mnemonics still require full `M`, not just `Zmmul`. Important symbols are the `CHECK-ERROR` line/column anchors; the filename typo is notable but harmless.

# Research: sources/llvm-project/llvm/test/MC/ELF/common.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/common.s`
Broad coverage for `.comm` semantics: local vs global binding, directive-order independence, interaction with prior code references, explicit `.type`, and local common allocation into `.bss`. This is a key reference file for how LLVM models common symbols versus gas-like late `.bss` placement.

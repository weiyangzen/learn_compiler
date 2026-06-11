# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-offset.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-offset.s`
Exercises `.cfi_offset` with regular, flags, and segment-base pseudo-registers, then checks both raw bytes and `llvm-objdump --dwarf=frames` decoding. This is a good reference for register-number mapping beyond general-purpose registers.

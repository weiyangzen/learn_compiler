# Research: sources/llvm-project/llvm/test/MC/ELF/nobits-non-zero-value.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/nobits-non-zero-value.s`
Validates BSS/NOBITS restrictions: real bytes, fixups, non-zero fill, and non-zero `.org` in nobits sections are errors or warnings, while zero-fill variants remain legal. This is important ABI correctness coverage for sections that must not occupy file bytes.

# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-fde-encoding.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-fde-encoding.s`
Targets `.debug_frame` generation rather than `.eh_frame`, checking exact bytes after `.cfi_sections .debug_frame`. It is useful study material for the structural differences between debug-frame and eh-frame encodings.

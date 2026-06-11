# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-sections-empty.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sections-empty.s`
Checks that empty `.cfi_sections` disables both `.eh_frame` and `.debug_frame`, and causes subsequent `.cfi_startproc`/`.cfi_endproc` to be ignored. This is effectively configuration-state coverage for unwind section selection.

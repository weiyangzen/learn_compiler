# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-scope-errors.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-scope-errors.s`
Negative coverage for CFI scope rules: directives outside a frame, nested `.cfi_startproc`, and unfinished frames at EOF. The integration role is robustness and crash prevention in scope tracking.

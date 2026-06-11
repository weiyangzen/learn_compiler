# Research: sources/llvm-project/llvm/test/MC/ELF/align-zero.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/align-zero.s`
A parser acceptance test: `.align 0` must assemble without error. Its integration role is small but useful, documenting that zero alignment is legal input rather than a rejected corner case.

# Research: sources/llvm-project/llvm/test/MC/ELF/section-flags-changed.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/section-flags-changed.s`
Similar to the previous file, but for section flags: changing `.foo` from `"ax"` to `"awx"` or `""` is rejected. It protects assembler section table consistency.

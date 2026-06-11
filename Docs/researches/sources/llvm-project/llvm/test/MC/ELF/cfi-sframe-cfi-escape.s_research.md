# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-cfi-escape.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-sframe-cfi-escape.s`
Positive complement to the previous file: acceptable `.cfi_escape` patterns must still allow SFrame FDE generation, yielding three FDEs. This shows SFrame ignores only semantically problematic escapes, not all raw escapes.

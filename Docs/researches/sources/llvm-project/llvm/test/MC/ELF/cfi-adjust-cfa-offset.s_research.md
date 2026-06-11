# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-adjust-cfa-offset.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-adjust-cfa-offset.s`
Validates `.cfi_adjust_cfa_offset` both in assembly pretty-printing and in raw `.eh_frame` bytes/relocations, including multiple procedures. Key symbols are the implicit FDEs in `.eh_frame` and `.rela.eh_frame`; this is a precise encoding regression for DW_CFA offset delta accumulation.

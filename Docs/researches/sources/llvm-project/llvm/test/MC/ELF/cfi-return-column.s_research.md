# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-return-column.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-return-column.s`
Ensures `.cfi_return_column` affects CIE generation and deduplication: one CIE with return column 0, another with 65, and no third duplicate for the repeated 65 case. This is a useful integration test for CIE caching policy.

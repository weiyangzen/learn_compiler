# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-escape.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-escape.s`
Ensures raw `.cfi_escape` bytes are preserved and round-trip in assembly output. This is important because escape directives bypass higher-level validation; the risk is silent rewriting or re-encoding.

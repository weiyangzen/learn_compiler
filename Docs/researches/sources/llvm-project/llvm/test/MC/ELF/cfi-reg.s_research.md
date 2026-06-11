# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-reg.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-reg.s`
Round-trip test that numeric and textual register forms in `.cfi_offset` normalize to canonical assembly names (`%rbp`, `%rsi`, `%rbx`). It is mainly a parser/pretty-printer consistency check.

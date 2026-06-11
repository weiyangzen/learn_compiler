# Research: sources/llvm-project/llvm/test/MC/ELF/lto-set-conditional.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/lto-set-conditional.s`
Exercises `.lto_set_conditional`, where symbols are emitted only if their controlling symbol materializes; pending conditionals flush when `a` appears, later ones emit immediately, nonexistent controllers keep symbols absent. This is another LLVM-specific symbol-table control feature.

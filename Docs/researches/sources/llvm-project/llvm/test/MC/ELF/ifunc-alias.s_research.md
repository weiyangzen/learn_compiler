# Research: sources/llvm-project/llvm/test/MC/ELF/ifunc-alias.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/ifunc-alias.s`
Tests that aliases of a GNU indirect function retain `IFUNC` type through chained `.set`, unless explicitly retyped to something else like `@tls_object`. This is symbol-type propagation logic.

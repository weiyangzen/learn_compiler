# Research: sources/llvm-project/llvm/test/MC/ELF/ifunc-gnu.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/ifunc-gnu.s`
Checks that defining an `@gnu_indirect_function` changes OSABI from `NONE` to `GNU` on Linux but preserves a non-GNU OSABI like FreeBSD. It ties ifunc semantics to ELF header policy.

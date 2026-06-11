# Research: sources/llvm-project/llvm/test/MC/ELF/dwo-restrict-relocs.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/dwo-restrict-relocs.s`
Rejects relocations to/from `.dwo` sections under split DWARF. This enforces the invariant that dwo side objects contain only relocation-free debug payload.

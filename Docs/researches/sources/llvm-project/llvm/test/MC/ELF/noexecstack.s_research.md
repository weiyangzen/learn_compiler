# Research: sources/llvm-project/llvm/test/MC/ELF/noexecstack.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/noexecstack.s`
Checks `-no-exec-stack` adds `.note.GNU-stack` on ELF/Linux, while default Linux and Solaris behavior differ. This is ELF note-generation policy, not codegen.

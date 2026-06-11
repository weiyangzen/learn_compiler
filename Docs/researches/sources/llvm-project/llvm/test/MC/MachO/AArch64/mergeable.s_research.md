# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/mergeable.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/mergeable.s`
Purpose: checks symbol-vs-section relocation choice for references into mergeable sections. `L0` in `__literal4` and `L1` in `__cstring` are emitted both as plain `S` and `S+K`; the expected rule is that plain symbol address can fold to a section relocation, while symbol-plus-offset stays symbol-based. Study note: this exercises Mach-O atomization semantics around mergeable data, which are easy to break if section classification changes.

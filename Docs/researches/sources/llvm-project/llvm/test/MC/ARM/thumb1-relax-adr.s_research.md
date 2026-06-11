# Research: sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-adr.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb1-relax-adr.s`
Purpose: ensures Mach-O Thumb1 `adr` needing relocation is rejected as `unsupported relocation type`. Important symbol pair is `_func1` and referenced `_func2`, with line-number-based diagnostic matching. Study note: this is format-specific, not a generic Thumb1 range test.

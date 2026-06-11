# Research: sources/llvm-project/llvm/test/MC/ARM/seh.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/seh.s`
Comprehensive end-to-end SEH emission test checking section layout, relocations into `.xdata`/`.pdata`, unwind opcodes, handlers, fragments, and conditional epilogues. Important symbols are `func`, `func2`, `func3`, `fragment`, `condepilog`, plus `smallFunc`/`handlerFunc` as no-op/no-unwind corner cases. This is the anchor file for Windows ARM unwind metadata generation across assembler text and object round-tripping.

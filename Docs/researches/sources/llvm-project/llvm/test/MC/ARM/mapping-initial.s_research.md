# Research: sources/llvm-project/llvm/test/MC/ARM/mapping-initial.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mapping-initial.s`
Purpose: verifies the initial mapping symbol emitted for a pure code section is `$a` in ARM mode or `$t` in Thumb mode. Important symbol is the single `add r0, r0, r0`; configuration compares endianness too. Integration role is ELF ARM mapping symbol generation for tools that distinguish code/data in executable sections.

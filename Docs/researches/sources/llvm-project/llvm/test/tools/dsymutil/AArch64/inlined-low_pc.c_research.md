# Research: sources/llvm-project/llvm/test/tools/dsymutil/AArch64/inlined-low_pc.c

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/AArch64/inlined-low_pc.c`
Purpose: dsymutil regression test source for inlined-subroutine `DW_AT_low_pc` handling on arm64. Important content: tiny `foo`/`bar` C program plus `RUN:` lines invoking dsymutil with both `classic` and `parallel` linkers and checking dwarfdump output for `bar` and its inlined `foo` sharing low PC `0x10040`. Dependencies/integration: depends on the dummy debug map and prebuilt inputs under `Inputs/inlined-low_pc`. Risks/study notes: this is mostly a test script with embedded source; the check guards against incorrect inline range emission.

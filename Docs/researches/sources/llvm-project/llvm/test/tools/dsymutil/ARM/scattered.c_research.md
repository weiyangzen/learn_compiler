# Research: sources/llvm-project/llvm/test/tools/dsymutil/ARM/scattered.c

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/ARM/scattered.c`
Purpose: dsymutil regression test for ARM scattered relocation handling. Important content: `RUN:` lines invoke dsymutil with classic and parallel linkers against `dummy-debug-map.map` and `Inputs/scattered-reloc/`; source defines `int bar = 42;` and FileCheck expectations target a `DW_TAG_variable` with `DW_OP_addr 0x10010`. Dependencies/integration: relies on companion assembly inputs to model scattered relocations. Risks/study notes: the visible CHECK lines are oddly formatted in the prompt, but intent is still clear.

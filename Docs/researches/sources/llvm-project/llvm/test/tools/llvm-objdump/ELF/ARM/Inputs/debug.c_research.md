# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/Inputs/debug.c

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/Inputs/debug.c`
- Purpose: Simple C source with `foo` and `bar`, used to generate ARM debug-info/disassembly fixtures. The code is intentionally tiny so variable-location tracking is easy to inspect.
- Dependencies/integration/risk/study notes: Important symbols are the local variables `x` and `y` in `foo`. This source matters mostly as provenance for the larger handwritten DWARF assembly test.

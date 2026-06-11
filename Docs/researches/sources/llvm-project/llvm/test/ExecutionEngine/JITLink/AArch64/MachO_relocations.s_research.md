# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_relocations.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_relocations.s`
Purpose: large Mach-O/AArch64 relocation suite covering local/external branches, GOTPAGE/GOTPAGEOFF, PAGE21/PAGEOFF12, unsigned pointers, subtractor relocations, alt-entry expressions, `@got - .`, no-dead-strip, zero-fill, and section alignment. Important symbols include `named_func`, `named_data`, the many `test_*` relocation sites, and anonymous labels in `__DATA`; integration is entirely via `jitlink-check` expressions. Risk/study note: this file is the Mach-O analogue of the ELF relocation catalog and encodes many atom-level semantics.

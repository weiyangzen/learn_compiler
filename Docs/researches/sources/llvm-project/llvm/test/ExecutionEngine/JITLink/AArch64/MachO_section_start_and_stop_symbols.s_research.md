# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_section_start_and_stop_symbols.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_section_start_and_stop_symbols.s`
Purpose: Mach-O section-boundary symbol test using `section$start$...` and `section$end$...`. `_y` and `_z` capture the start/end of `__DATA,__custom_section`, and the check asserts the span equals the 4-byte `_x` payload.

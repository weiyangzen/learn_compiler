# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_armv7plus.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_armv7plus.s`
Purpose: focused test for ARMv7+ `movw/movt` absolute relocations. The main symbols are `movw`, `movt`, and synthetic external `data_symbol`; integration checks low/high 16-bit extraction through operand decoders. Risk: operand indices matter because implicit predicate operands shift decoder positions.

# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch64_relocations.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch64_relocations.s`
Purpose: LoongArch64 relocation coverage matching the 32-bit file but with 64-bit load/call forms and `CALL36`. Important symbols are `test_external_call36`, `test_gotpage_external`, `local_func_call36`, and `named_data`; integration is via operand decoding and GOT/stub checks.

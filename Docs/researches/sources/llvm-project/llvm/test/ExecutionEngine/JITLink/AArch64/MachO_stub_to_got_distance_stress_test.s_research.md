# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_stub_to_got_distance_stress_test.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_stub_to_got_distance_stress_test.s`
Purpose: stress test for stub-to-GOT distance overflows on Mach-O AArch64. The huge common `_empty_space` forces segment separation beyond `2^20`, so the test protects LDR-literal relocation handling in stub generation without needing explicit `jitlink-check` formulas.

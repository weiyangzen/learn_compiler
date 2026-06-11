# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_arm.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_arm.s`
Purpose: validates ARM-state branch-range extension stubs for external calls/jumps. `test_arm_jump` and `test_arm_call` both target external `ext`, and `jitlink-check` asserts branches land on generated stub addresses rather than directly on the external. Integration role: covers stub generation policy, not just relocation patching.

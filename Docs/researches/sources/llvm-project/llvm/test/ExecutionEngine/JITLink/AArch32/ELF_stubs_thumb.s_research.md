# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_thumb.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_thumb.s`
Purpose: Thumb-side stub generation regression. `test_external_call` and `test_external_jump` both branch to external `ext`, and the checks confirm generated stubs are the actual branch targets for BL and B encodings.

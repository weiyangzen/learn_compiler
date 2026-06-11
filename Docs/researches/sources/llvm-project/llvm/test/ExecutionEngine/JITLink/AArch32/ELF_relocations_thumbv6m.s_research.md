# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv6m.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv6m.s`
Purpose: Thumb-only pre-v7 branch relocation test. It checks `R_ARM_THM_CALL` on `call_site` to `call_target_thumb`, across `thumbv6m`, `thumbv7m`, and `thumbv7` assemblings, ensuring JITLink interprets Thumb BL operands correctly.

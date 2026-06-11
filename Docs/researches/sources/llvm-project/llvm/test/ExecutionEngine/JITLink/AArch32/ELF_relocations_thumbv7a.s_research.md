# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv7a.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv7a.s`
Purpose: mixed Arm/Thumb interworking test in Thumb state. `call_site` is Thumb code branching to ARM `call_target_arm`; the interesting dependency is `R_ARM_THM_CALL` plus mode-switch semantics encoded in the target address.

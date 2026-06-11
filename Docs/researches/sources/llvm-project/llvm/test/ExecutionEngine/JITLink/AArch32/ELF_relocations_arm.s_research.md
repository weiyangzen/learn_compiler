# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_arm.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_arm.s`
Purpose: verifies core ARM-state branch relocations across ARM and Thumb targets. Key symbols are `call_site_a2a`, `call_site_a2t`, `jump24_site`, and their targets; dependencies are `R_ARM_CALL` and `R_ARM_JUMP24` encoding plus operand decoding in `jitlink-check`. Study note: it explicitly covers interworking by calling a Thumb target from ARM code.

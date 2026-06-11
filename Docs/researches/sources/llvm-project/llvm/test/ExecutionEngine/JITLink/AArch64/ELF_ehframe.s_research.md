# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_ehframe.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_ehframe.s`
Purpose: debug-only test that `.eh_frame` is split into CIE/FDE records and edges are fixed up correctly on ELF/AArch64. Important symbols are `main` and `dup`, each with `.cfi_*` state and throwing-call sequences; integration depends on `-debug-only=jitlink` trace text rather than execution. Risk: debug-log tests can be churn-prone if wording changes.

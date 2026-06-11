# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/external_weak_main.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/Inputs/external_weak_main.s`
Purpose: companion fixture defining weak `foo` returning `0` plus `main` that calls `foo` using PPC64 TOC prologue conventions. Integration role: creates a collision where both linked files weakly define `foo`.

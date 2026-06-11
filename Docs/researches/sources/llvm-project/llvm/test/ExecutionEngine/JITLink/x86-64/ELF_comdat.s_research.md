# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_comdat.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_comdat.s`
Purpose: basic ELF COMDAT acceptance test with two groups (`g1`, `g2`) each spanning multiple sections. `g1/g2` call `test1/test2` in group-specific `.baz` sections, and `main` is trivial. Integration role: ensures JITLink handles ELF section groups/comdat without crashing. Risk: no coalescing or liveness assertions.

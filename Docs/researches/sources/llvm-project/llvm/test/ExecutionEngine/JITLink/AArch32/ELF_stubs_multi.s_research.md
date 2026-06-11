# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_multi.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_stubs_multi.s`
Purpose: proves a single external symbol may require multiple stub variants. `test_stub_thumb` and `test_stub_arm` both branch to `ext` from different instruction sets, and checks use `stub_addr(..., thumb)` vs `stub_addr(..., arm)`. Study note: this guards against overly aggressive stub deduplication.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch_extension.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch_extension.s`
Positive directive test showing `.arch_extension sve` enables SVE, `.arch_extension sve2` after `nosve` re-enables implied SVE, and `.arch_extension nosve2` does not disable plain SVE. This documents subtle one-way feature implications in assembler directive handling.

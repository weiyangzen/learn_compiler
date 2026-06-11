# Research: sources/llvm-project/llvm/test/MC/AArch64/ELF_ARM64_large-relocations.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/ELF_ARM64_large-relocations.s`
Purpose: tests large-code-model `.eh_frame` relocation on AArch64, including big-endian. Important symbol `g` is a trivial function with CFI, and the `rtdyld-check` computes the FDE PC-begin field relative to `.eh_frame` when `.text` is mapped to `0xffff000000000000`. Dependencies/integration: `llvm-mc -large-code-model`, `llvm-rtdyld`, both LE and BE triples. Risks/study notes: a focused relocation stress test for huge addresses rather than function behavior.

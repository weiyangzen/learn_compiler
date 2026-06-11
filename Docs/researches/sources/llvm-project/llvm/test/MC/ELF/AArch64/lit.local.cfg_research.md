# Research: sources/llvm-project/llvm/test/MC/ELF/AArch64/lit.local.cfg

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/AArch64/lit.local.cfg`
Purpose: overrides the parent X86-based gating so AArch64 ELF tests run when AArch64 is available. Important config is resetting `config.unsupported` from the parent condition.

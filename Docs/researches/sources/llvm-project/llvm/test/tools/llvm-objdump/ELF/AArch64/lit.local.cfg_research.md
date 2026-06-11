# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/lit.local.cfg

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/lit.local.cfg`
- Purpose: lit gate for the AArch64-specific ELF objdump tests.
- Dependencies/integration/risk/study notes: It simply marks the directory unsupported if `AArch64` is absent from configured targets. No ABI content, but essential harness plumbing.

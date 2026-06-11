# Research: sources/llvm-project/llvm/test/MC/Mips/rotations32-bad.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/rotations32-bad.s`
Negative test ensuring 64-bit rotate pseudos (`drol`, `dror`) are rejected for 32-bit CPUs from `mips32` through `mips32r6`. It confirms feature gating across both register and immediate forms, so it protects against the assembler accidentally accepting 64-bit aliases on 32-bit targets.

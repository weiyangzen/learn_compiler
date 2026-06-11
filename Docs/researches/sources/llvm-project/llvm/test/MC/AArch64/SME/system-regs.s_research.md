# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs.s`
Main encoding/disassembly test for SME-visible system registers and SVCR pseudo-operations. It covers `mrs/msr` for SMCR/SMPRI/SMPRIMAP/SMIDR/TPIDR2/SVCR-related names plus the `msr SVCR* , #0/#1` aliases that disassemble as `smstart`/`smstop`; without SME the raw `S3_*` forms appear. Integration role is ABI/tooling relevant because it fixes textual names, encodings, and alias spellings for privileged register access.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ldr.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldr.s`
This positive file verifies `ldr zt0, [base]` for several bases, including `sp`, under `+sme2`. It checks encoding bytes, feature rejection, and disassembly stability for the special lookup-table register `zt0`. Integration-wise, it is the positive companion to `ldr-diagnostics.s` and documents that the instruction surface is intentionally minimal.

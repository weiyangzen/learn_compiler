# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterBanks.td

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsRegisterBanks.td`
Defines the two logical GlobalISel register banks: `GPRBRegBank` for `GPR32`/`GPR64` and `FPRBRegBank` for `FGR64`/`AFGR64`/`MSA128D`. Its role is foundational for generated `MipsGenRegisterBank.inc` data; the notable constraint is that bank modeling is intentionally coarse, so the richer behavior lives in custom C++ mapping code.

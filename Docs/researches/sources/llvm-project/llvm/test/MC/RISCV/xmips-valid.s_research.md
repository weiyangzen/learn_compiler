# Research: sources/llvm-project/llvm/test/MC/RISCV/xmips-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xmips-valid.s`
Purpose: positive encoding/disassembly coverage for enabled MIPS vendor extensions on RV64. Important symbols/config: `mips.pause/ehb/ihb`, `mips.pref`, `mips.ccmov`, and pair load/store instructions `swp/sdp/ldp/lwp`. Dependencies/integration: checks mnemonic registration, operand syntax, and disassembler formatting under a combined `-mattr` set; risk/study note: no RV32 variant here.

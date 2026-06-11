# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7-scr2.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7-scr2.s`
- Purpose: minimal regression for Armv9.7-A `FEAT_SCR2_EL3`, specifically `SCR2_EL3`.
- Important symbols/configuration: one `mrs x0, SCR2_EL3` and one `msr SCR2_EL3, x0`; `CHECK-UNKNOWN` only checks raw hex word, while `CHECK-INST` validates named decode.
- Dependencies: standard `llvm-mc`/`llvm-objdump`/`FileCheck` flow.
- Integration role: confirms the new EL3 system register is wired into both parser and disassembler.
- Risks/study notes: very narrow scope; if operand rules or feature gating matter, they are not exercised here.

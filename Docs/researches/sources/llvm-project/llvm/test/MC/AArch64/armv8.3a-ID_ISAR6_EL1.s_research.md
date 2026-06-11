# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-ID_ISAR6_EL1.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-ID_ISAR6_EL1.s`
- Purpose: validates that `ID_ISAR6_EL1` becomes readable only with `+v8.3a`.
- Important symbols/configuration: positive `mrs x0, ID_ISAR6_EL1` encoding under `+v8.3a`; generic build must emit “expected readable system register”.
- Dependencies: system-register feature gating by architecture version.
- Integration role: tiny but precise regression test for newly added ID register exposure.
- Risks: none beyond sysreg table drift.
- Study notes: no write form is tested here; write rejection is covered in diagnostics elsewhere.

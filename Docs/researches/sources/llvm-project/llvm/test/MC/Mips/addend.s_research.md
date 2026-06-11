# Research: sources/llvm-project/llvm/test/MC/Mips/addend.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/addend.s`
Purpose: regression test for resolving `.word _foo+8-.` into section data without crashing or miscomputing the addend. Important symbols/configuration: MIPS32r6, relocatable object, expected `.text` data word `0x00000008`. Integration role: covers expression folding with current-location subtraction; risk is leaving an unnecessary relocation or computing the wrong delta.

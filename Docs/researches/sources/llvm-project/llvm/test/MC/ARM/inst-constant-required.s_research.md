# Research: sources/llvm-project/llvm/test/MC/ARM/inst-constant-required.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-constant-required.s`
Purpose: verifies `.inst` requires a constant expression, not a label/symbol reference. Important symbols are `.Label`, `movs r0, r0`, and `.inst .Label`. Integration role is raw instruction directive operand checking; risk is accidental relaxation into relocatable data, which this test forbids.

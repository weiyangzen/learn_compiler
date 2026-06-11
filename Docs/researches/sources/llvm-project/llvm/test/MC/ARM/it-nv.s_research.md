# Research: sources/llvm-project/llvm/test/MC/ARM/it-nv.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/it-nv.s`
Purpose: validates legal vs unpredictable IT predicate sequences involving `al`. Important symbols are invalid `ite/itee/itet/itte/ittte al` and valid `it/itt/ittt/itttt al`, plus a normal `ite eq` example. Integration role is IT mask/predicate legality checking; risk is parser acceptance of architecturally unpredictable sequences.

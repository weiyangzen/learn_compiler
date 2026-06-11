# Research: sources/llvm-project/llvm/test/MC/MachO/variable-errors.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/variable-errors.s`
Purpose: verifies variable expressions fail when they depend on an undefined symbol. Important symbols/configuration: `t0_x = t0_a - t0_b` and checked diagnostic `cannot evaluate undefined symbol 't0_b'`. Integration role: protects absolute-expression evaluation rules; risk is deferring the error or misclassifying it as a relocation.

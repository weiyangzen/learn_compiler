# Research: sources/llvm-project/llvm/test/MC/Mips/cnmips/invalid.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/cnmips/invalid.s`
Purpose: validates immediate range checking for Octeon-specific instructions. Important symbols/configuration: `bbit*`, `ins`, `seqi`, and `snei` are tested with out-of-range signed and unsigned immediates and must report the exact bit-width/range error. Integration role: protects operand-class validation in CNMIPS instruction definitions; risk is accepting invalid encodings or reporting the wrong constraint.

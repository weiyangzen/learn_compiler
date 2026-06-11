# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fmls.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fmls.s`
- Positive assembler/disassembler test for predicated and indexed `fmls`.
- Validates encoding of the same maximal lane operands as `fmla.s`, plus legal prefixing patterns with `movprfx`.
- Study note: useful paired reference with `fmla.s` when reading the SVE multiply-accumulate table layout.

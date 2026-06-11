# Research: sources/llvm-project/llvm/test/MC/Mips/micromips32r6/valid.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips32r6/valid.s`
- Purpose: large positive suite for microMIPS32r6 instruction encoding, aliasing, feature selection, and FP64/r6 additions.
- Important symbols/config: `-mcpu=mips32r6 -mattr=micromips`; spans r6 branches/calls (`beqc`, `balc`, `jialc`, `jalrc`), new ALU ops, compressed forms, control/system ops, coprocessor transfers, load/store variants, FP arithmetic/compare/class/convert/select instructions, and legacy aliases rewritten to r6-preferred forms.
- Integration/risk/study notes: this is the main reference for r6 instruction-set shape; it also shows what baseline mnemonics get canonicalized to in r6, such as `addiupc` printing as `lapc` in some cases.

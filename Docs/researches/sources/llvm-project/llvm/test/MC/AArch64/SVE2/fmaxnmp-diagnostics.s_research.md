# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxnmp-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmaxnmp-diagnostics.s`
Purpose: negative semantic coverage for `fmaxnmp`, the NaN-minimizing pairwise max form. It checks destination/source matching, valid widths, equal element sizes, `/m` predicate mode, and restricted predicate range. Integration role is the validator side of FP pairwise-reduction instructions; risk is repetitive but fragile exact diagnostics. Study note: this file has the same structural rule set as `faddp-diagnostics.s`, just for a different FP opcode.

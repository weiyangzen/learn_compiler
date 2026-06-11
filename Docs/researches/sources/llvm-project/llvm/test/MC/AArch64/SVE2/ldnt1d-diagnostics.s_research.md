# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1d-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1d-diagnostics.s`
Purpose: negative tests for non-temporal doubleword load `ldnt1d`. It rejects illegal destination widths, bad base-vector widths, vector offset operands, `/m` predicate mode, out-of-range restricted predicates, malformed vector lists, and use after `movprfx`. Integration role is semantic validation for the simplest of the `ldnt1*` family. Study note: result type is only `{ z*.d }`, unlike the widening sign-extending forms.

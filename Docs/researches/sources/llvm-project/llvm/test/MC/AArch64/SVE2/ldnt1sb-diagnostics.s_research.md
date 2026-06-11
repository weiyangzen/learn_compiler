# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sb-diagnostics.s`
Purpose: negative tests for sign-extending byte non-temporal load `ldnt1sb`, exercising invalid result widths, bad base-vector widths, invalid offsets, predicate mode/range errors, bad vector lists, and MOVPRFX incompatibility. Integration role is semantic validation for signed-extending gather loads. Study note: `.s` and `.d` destinations are the legal widened forms being implicitly specified.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sw-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sw-diagnostics.s`
Purpose: negative tests for sign-extending word non-temporal load `ldnt1sw`, rejecting all non-`.d` result types, bad base widths, vector offsets, invalid predicate usage, malformed vector lists, and use after `movprfx`. Integration role is validator coverage for the final signed-widening member of the `ldnt1*` family. Study note: because only `.d` results are legal, the diagnostics are slightly narrower than the byte/halfword variants.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1w-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1w-diagnostics.s`
Purpose: negative tests for zero-extending/non-widening word non-temporal load `ldnt1w`, covering illegal result widths, bad base widths, invalid offsets, wrong predicate mode/range, bad vector lists, and MOVPRFX incompatibility. Integration role is parser/validator coverage for another gather-load form. Study note: legal destinations are `.s` and `.d`, unlike `ldnt1sw` where only `.d` is allowed.

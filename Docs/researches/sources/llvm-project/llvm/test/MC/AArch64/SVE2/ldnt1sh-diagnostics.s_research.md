# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sh-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sh-diagnostics.s`
Purpose: negative validation for sign-extending halfword non-temporal loads `ldnt1sh`. It covers illegal result widths, bad base-vector widths, invalid offset types, wrong predicate mode/range, invalid vector lists, and MOVPRFX hazards. Integration role is gather-load semantic coverage. Study note: it closely parallels `ldnt1sb-diagnostics.s` but for halfword sources.

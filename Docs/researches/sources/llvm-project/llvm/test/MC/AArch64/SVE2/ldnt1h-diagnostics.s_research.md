# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1h-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1h-diagnostics.s`
Purpose: negative validation for non-temporal halfword load `ldnt1h`, including illegal result widths, invalid base-vector element widths, bad offsets, predicate misuse, vector-list shape errors, and MOVPRFX hazards. Integration role is operand-shape coverage for widening/non-widening load spellings. Study note: the accepted result types are `.s` and `.d`, not `.h`, which is the key semantic rule being protected.

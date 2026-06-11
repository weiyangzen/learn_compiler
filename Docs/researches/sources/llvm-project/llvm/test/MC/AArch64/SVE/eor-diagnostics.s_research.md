# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/eor-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/eor-diagnostics.s`
Large negative test for `eor`, spanning logical-immediate validity, tied operand rules for immediate and predicated vector forms, width matching, restricted predicate ranges, predicate-register `.b` requirements, `/z` vs `/m` behavior for predicate-result forms, and movprfx constraints. It is both a parser regression suite and an implicit specification of the instruction’s overloaded syntax families.

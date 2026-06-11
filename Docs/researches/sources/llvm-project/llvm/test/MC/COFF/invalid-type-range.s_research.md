# Research: sources/llvm-project/llvm/test/MC/COFF/invalid-type-range.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/invalid-type-range.s`
Purpose: checks numeric range validation for COFF `.type` values inside a symbol definition. Important directive is `.type 65536`; integration is symbol metadata validation, with no broader dependencies beyond `llvm-mc`.

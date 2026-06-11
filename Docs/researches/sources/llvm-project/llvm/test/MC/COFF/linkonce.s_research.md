# Research: sources/llvm-project/llvm/test/MC/COFF/linkonce.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/linkonce.s`
Purpose: checks valid `.linkonce` mappings to COMDAT section characteristics and auxiliary section-definition selection codes. Important sections are `s1`..`s8` and `.foo$bar`; integration is COFF COMDAT emission, with risk around mapping textual policies (`one_only`, `same_size`, `newest`, etc.) to correct symbol aux fields.

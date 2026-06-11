# Research: sources/mold/lib/bitvector.h

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/bitvector.h`
- Purpose: compact bitset utility with proxy element access and a few in-place boolean/shift operations.
- Important symbols: `BitvectorProxy`, `Bitvector`, `operator|=`, `operator&=`, `operator<<=` constrained to one-bit shift, `operator[]`.
- Dependencies/integration: core data structure for `MultiGlob` NFA simulation.
- Risks/study notes: `resize()` clears contents; `operator<<=` asserts `n == 1`, so it is not a general shift container.

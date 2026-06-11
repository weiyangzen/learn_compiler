# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid.s`
- Purpose/coverage: large negative operand-validation suite for instructions that exist in MIPS64r6 but should be rejected for bad operands, ranges, register numbers, branch targets, or directive-state interactions. It covers immediate width/range checks (`align`, `aui`, `dext*`, `dins*`, `cache`, `pref`, `lapc`, `lsa`/`dlsa`), register validity, branch operand constraints, and branch range/alignment diagnostics.
- Notes: Uses `local_label`, `.set noreorder`, and `.set noat`, so it also exercises parser state around branches and aliases. Risks are high brittleness from exact column/line expectations and commented-out `FIXME` cases that mark known missing predicate handling.

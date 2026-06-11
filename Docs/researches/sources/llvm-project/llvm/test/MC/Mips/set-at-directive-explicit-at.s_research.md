# Research: sources/llvm-project/llvm/test/MC/Mips/set-at-directive-explicit-at.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-at-directive-explicit-at.s`
Validates the documented `.set at=$reg` syntax and the warning behavior when `$at` is used without `.set noat`. Important cases are explicit `$1`, `$at`, remapping to other registers, and confirming warnings report the current AT register number; this tests assembler state tracking more than encoding.

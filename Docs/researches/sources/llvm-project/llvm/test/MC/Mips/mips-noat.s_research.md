# Research: sources/llvm-project/llvm/test/MC/Mips/mips-noat.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-noat.s`
- Purpose/coverage: negative test that pseudo-instructions needing `$at` fail under `.set noat` or `.set at=$0`, while the same expansion succeeds when assembler temporary use is enabled.
- Integration/risk/study notes: uses `not llvm-mc` plus stdout/stderr checks, so it validates both expansion behavior and exact diagnostic text; this guards a common assembler-state bug where macro expansion ignores `.set` availability of `$1`.

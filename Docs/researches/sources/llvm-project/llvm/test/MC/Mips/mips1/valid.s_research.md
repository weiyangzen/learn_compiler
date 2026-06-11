# Research: sources/llvm-project/llvm/test/MC/Mips/mips1/valid.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips1/valid.s`
- Purpose/coverage: very broad positive MIPS1 syntax/alias test with `-show-encoding -show-inst`; covers integer/FP ops, aliases/pseudos, relocations, branch/jump fixups, coprocessor moves, and special instruction spellings.
- Integration/risk/study notes: especially important symbols/configuration are `.set noat`, later `.set at`, local label `1:`, and the trailing `%hi/%lo(g_8)` relocation cases; study note is that it documents many canonical rewrites (`move`, `neg`, `not`, `sgt`, shift aliases) and also validates the assembler-emitted rounding-mode sequence for `trunc.w.{s,d}`.

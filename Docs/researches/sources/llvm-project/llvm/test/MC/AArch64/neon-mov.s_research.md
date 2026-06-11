# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-mov.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-mov.s`
Purpose: broad immediate and register-move syntax test for NEON, covering `movi`, `mvni`, immediate `bic/orr`, masked `msl` forms, byte masks, scalar `d` aliases, FP immediates via `fmov`, and register-copy aliases via `mov`/`orr`. Important symbols are the accepted immediate syntaxes (`lsl`, `msl`, bytemask literals) and alias normalization where `mov` often reprints canonically. Integration role is high-value parser coverage because many of these forms share mnemonic space but encode differently; risk is that semantic range limits are not tested here. Study note: this file is one of the best references for NEON immediate encodings and alias behavior.

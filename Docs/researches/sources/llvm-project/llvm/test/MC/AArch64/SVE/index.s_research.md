# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/index.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/index.s`
Purpose: positive encode/decode coverage for all four `index` addressing/source combinations: immediate/immediate, immediate/scalar, scalar/immediate, scalar/scalar, over `.b/.h/.s/.d`. Important symbols: signed immediates, `wzr`/`xzr`, width-specific scalar classes, and full toolchain harness. Integration role: broad regression suite for a highly overloaded vector-sequence constructor. Risks/study notes: this file is the authoritative map of which scalar class pairs with each element width.

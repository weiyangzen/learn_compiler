# Research: sources/llvm-project/llvm/test/MC/AArch64/ete-sysregs.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/ete-sysregs.s`
Purpose: verifies ETE system-register names, aliases, and encodings for `mrs`/`msr`. Key symbols are `TRCRSR` and `TRCEXTINSELR` with numbered aliases `0..3`; integration is AArch64 sysreg tables, with risk around alias canonicalization in printed assembly.

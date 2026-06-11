# Research: sources/llvm-project/llvm/test/MC/Mips/set-mips-directives.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/set-mips-directives.s`
Positive version of ISA-mode switching with `.set mips1` through `.set mips64r6`. It demonstrates that the directive stream updates accepted instruction set incrementally and that emitted printed assembly reflects normalized syntax; study note: `mips32r3/r5` here matter mostly as aliases that inherit `rotr` capability.

# Research: sources/llvm-project/llvm/test/MC/RISCV/attribute-arch-sifive.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/attribute-arch-sifive.s`
Purpose: checks normalization and implied-extension expansion for several SiFive-specific `xsfmm*` and `xsfmmbase` architecture strings. Important symbols are only attribute strings; output shows derived dependencies like `zve32x`, `zvl*`, `f`, and `d`. Integration role: arch-string canonicalization test for vendor extensions. Risk/study note: these checks encode dependency rules, so changes to extension implication policy will surface here.

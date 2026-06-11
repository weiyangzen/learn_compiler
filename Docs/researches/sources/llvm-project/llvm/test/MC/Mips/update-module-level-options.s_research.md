# Research: sources/llvm-project/llvm/test/MC/Mips/update-module-level-options.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/update-module-level-options.s`
Tests interaction between module-level options and later `.set` changes for odd FPU register policy. Starting from `-mattr=+fp64,-nooddspreg`, `.module nooddspreg` forbids `$f1`, `.set oddspreg` temporarily allows it, and `.set mips0` restores module-level restrictions; key study point is that `.set mips0` restores module state, not just command-line ISA.

# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchExpandPseudoInsts.cpp

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchExpandPseudoInsts.cpp`
Contains two machine passes: pre-RA expansion for address/call pseudos and post-RA expansion for a smaller set (`PseudoCopyCFR`, medium-model calls). The pre-RA pass is the heavy one: `expandPcaxxu12iInstPair`, `expandLargeAddressLoad`, `expandLoadAddress*`, `expandLoadAddressTLSDesc`, and `expandFunctionCALL` materialize code-model-dependent relocation sequences, while `annotateTableJump` traces virtual-register defs to associate indirect jumps with JTIs. Main integration role is bridging high-level pseudos to legal machine instructions before register allocation or final emission; the main risk is duplication with the MC asm parser’s pseudo expansion logic, which must stay relocation-compatible across code models and TLS modes.

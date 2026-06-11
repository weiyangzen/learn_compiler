# Research: sources/llvm-project/llvm/unittests/MC/MCDisassemblerTest.cpp

Source group: `group-007251-75935e83d3c2`
Grouped report: `Docs/researches/groups/group-007251-75935e83d3c2_research.md`

## `sources/llvm-project/llvm/unittests/MC/MCDisassemblerTest.cpp`
- Purpose: tests ordering/priority semantics of `SymbolInfoTy` used by MC disassembly symbol lookup, specifically for XCOFF.
- Important symbols/configuration: six synthetic `SymbolInfoTy` values vary by address, storage mapping class, label-ness, and names. Assertions target `operator<` semantics: address ordering, priority of storage-class-bearing symbols, `XMC_TC0` ordering, and label preference.
- Dependencies/integration/risk/study notes: small but backend-sensitive. If symbol prioritization changes, disassembler annotation quality changes without affecting decode correctness, so this test pins ordering policy.

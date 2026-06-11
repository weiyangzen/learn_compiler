# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vaes.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vaes.s`
Purpose: regression test for full-width AVX-512 VAES instructions `vaesdec`, `vaesdeclast`, `vaesenc`, and `vaesenclast`. Important configuration is ZMM-only coverage with register and memory-source forms, plus exact checks for 2-uOp register forms, 3-uOp memory forms, and mixed port usage across `SBPort0`, `SBPort1`, `SBPort5`, and load ports. Integration role: this anchors Generic X86 AES scheduling data in MCA so changes to VAES itinerary/scheduling tables are visible in tests. Risks: only ZMM forms are covered here, so width-specific regressions rely on the separate VL test; exact fractional resource-pressure expectations are especially brittle because they depend on MCA’s instruction mix accounting. Study notes: all four VAES opcodes share the same model here, suggesting the test is validating family-wide scheduler equivalence rather than semantic differences between encrypt/decrypt or last/non-last rounds.

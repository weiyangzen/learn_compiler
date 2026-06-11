# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avxvnni.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avxvnni.s`
VEX-encoded VNNI test for XMM/YMM `vpdp*` instructions, using `{vex}` to force non-EVEX forms. It verifies a simpler matrix than the AVX-512 tests: reg vs mem only, constant `0.50` throughput, and balanced execution on `SPRPort00/01` with load ports for memory. Study note: this file is valuable for catching accidental coupling between EVEX masking logic and legacy/VEX scheduling.

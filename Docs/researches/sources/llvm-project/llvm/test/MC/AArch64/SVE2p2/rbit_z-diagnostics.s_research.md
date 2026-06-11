# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/rbit_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/rbit_z-diagnostics.s`
Diagnostic test for predicated `rbit` over `.b/.h/.s/.d`, covering restricted predicates, width mismatches, and movprfx hazards. A visible risk is the malformed first line comment (`/ RUN` instead of `// RUN`), which may weaken test execution if not corrected elsewhere.

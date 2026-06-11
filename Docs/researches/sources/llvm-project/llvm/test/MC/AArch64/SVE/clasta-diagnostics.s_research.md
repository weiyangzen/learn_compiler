# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/clasta-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/clasta-diagnostics.s`
Large negative file for `clasta`, covering restricted predicate range, valid scalar/vector destination-width pairings, invalid cross-width combinations, and movprfx hazards for scalar, FP-scalar, and vector destinations. It is a good study reference because it reveals that the mnemonic spans integer scalar, FP scalar, and vector destinations but still requires element-width agreement with the source vector.

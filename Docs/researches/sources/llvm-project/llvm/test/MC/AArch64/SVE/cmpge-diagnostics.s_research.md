# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpge-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmpge-diagnostics.s`
Negative validator for `cmpge`, structurally parallel to `cmpeq-diagnostics.s`: restricted predicate range, zeroing-only predication, width constraints, immediate range `[-16,15]`, and movprfx hazards. This keeps compare-family operand rules aligned across different relational mnemonics.

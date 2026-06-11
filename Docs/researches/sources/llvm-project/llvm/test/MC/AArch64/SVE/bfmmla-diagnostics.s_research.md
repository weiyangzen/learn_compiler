# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmmla-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfmmla-diagnostics.s`
Negative BF16 validator for `bfmmla`, focused on width mismatches and predicated movprfx hazards. It is intentionally compact because `bfmmla` has a simpler operand model than the lane-indexed BF16 multiply-accumulate tests.

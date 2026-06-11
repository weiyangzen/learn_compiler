# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fadda-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fadda-diagnostics.s`
Negative test for `fadda`, checking scalar accumulator type legality, tied destination/accumulator operands, restricted predicate range, and movprfx incompatibility. Since `fadda` reduces under a predicate into a scalar FP register, operand-shape mistakes are the main risk.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmax-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmax-diagnostics.s`
Negative parser tests for `bfmax` with `+sme2,+sve-b16b16`, checking 2- and 4-register tuple validity, alignment of the first tuple register, restricted scalar register use (`z0.h..z15.h`), and suffix consistency across operands. The test is valuable because it pins the exact tuple-validation behavior reused by related BF min/max instructions.

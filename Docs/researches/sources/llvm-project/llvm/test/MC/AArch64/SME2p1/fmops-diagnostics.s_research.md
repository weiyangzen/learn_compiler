# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmops-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmops-diagnostics.s`
Negative parser coverage for `fmops`, structurally identical to `fmopa-diagnostics.s`. It verifies the same predicate-register restrictions, matrix operand validity, and source element-width matching, but for the subtracting/signed opcode family. Study note: this file is mostly a guard against accidental parser divergence between `fmopa` and `fmops`.

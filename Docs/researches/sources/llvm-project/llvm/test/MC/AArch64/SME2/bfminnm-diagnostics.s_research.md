# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfminnm-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfminnm-diagnostics.s`
Negative tests for `bfminnm`, mirroring the `bfmin` diagnostics on tuple legality, restricted scalar operands, and mismatched suffix handling. Study note: together with the `bfmax*` files, this subset documents a highly regular family of BF tuple instructions whose main differences are mnemonic and opcode bits, not parser shape.

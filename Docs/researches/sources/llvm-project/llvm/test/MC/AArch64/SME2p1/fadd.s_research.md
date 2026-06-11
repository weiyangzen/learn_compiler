# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fadd.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fadd.s`
Large positive test matrix for `fadd` across `vgx2` and `vgx4` halfword-tile forms, accepted under either `+sme-f16f16` or `+sme-f8f16`. Important configuration is that the unknown check disables `sme2p1`, while the feature-required error mentions both acceptable feature sets. Integration role is encoder/disassembler regression coverage for floating accumulate tile ops; risk is that only `.h` destination forms visible here are covered.

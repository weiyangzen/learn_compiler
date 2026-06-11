# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch-negative.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch-negative.s`
Directive-level negative test for `.arch` feature toggling. It verifies that enabling `sme2p1`, `sve-b16b16`, `sme-b16b16`, or `sve-aes2` and then disabling the relevant feature with `+no...` causes later instructions (`sqcvt`, `bfclamp`, `bfadd`, `aesdimc`) to fail with the expected feature requirement. Integration role is assembler feature-state validation rather than instruction encoding; risk is dependency on exact feature-implication rules.

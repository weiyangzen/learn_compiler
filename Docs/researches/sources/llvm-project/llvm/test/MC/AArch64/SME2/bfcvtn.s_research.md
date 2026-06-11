# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvtn.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvtn.s`
Positive `bfcvtn` coverage under `+sme2`, again using the standard encode/disassemble/round-trip harness with four representative register selections. Its integration role is to keep the narrowing variant’s opcode and pretty-printer distinct from `bfcvt`; risk is narrow coverage beyond register-number variation.

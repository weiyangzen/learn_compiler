# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmops.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/fmops.s`
Positive MC test matrix for `fmops`, mirroring `fmopa.s` with distinct encodings. It validates pretty-print normalization, exact bytes, feature-required failure text, unknown decoding when `-sme2p1`, and round-trip disassembly. Integration role is opcode-level regression coverage for predicate-controlled outer-product subtract operations.

# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-crypto.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-crypto.s`
Purpose: encoding and gating coverage for AArch64 crypto instructions in NEON syntax. Key instructions are AES round/mix ops and SHA1/SHA256 helpers; integration is `+crypto`/`aes` feature gating and crypto opcode tables, with risk that plain `+neon` accidentally enables crypto encodings.

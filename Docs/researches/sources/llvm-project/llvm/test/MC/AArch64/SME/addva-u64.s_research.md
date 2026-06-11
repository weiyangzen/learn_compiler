# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addva-u64.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addva-u64.s`
Positive `.d`-tile version of `addva` under `+sme-i16i64`, verifying the extension-gated 64-bit form and larger ZA tile range. This complements `addva-u32.s` and ensures feature gating is per-variant rather than per-mnemonic only. Study note: compare the opcode byte against `addha-u64.s` to see the horizontal/vertical selector bit.

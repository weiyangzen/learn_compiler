# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/zero.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/zero.s`
Single-instruction smoke test for SME2 `zero {zt0}`. The harness validates encoding, disassembly, feature-required error, and fallback `<unknown>` decoding when SME2 is disabled. Its integration role is narrow but important: it proves the `zt0` tile-zeroing mnemonic is wired end-to-end in MC. Risk is low coverage depth because only one legal form is exercised.

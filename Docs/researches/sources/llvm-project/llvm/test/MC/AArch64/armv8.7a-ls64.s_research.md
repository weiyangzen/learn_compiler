# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-ls64.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-ls64.s`
Coverage for FEAT_LS64 instructions `ld64b`, `st64b`, `st64bv`, `st64bv0`, plus `ACCDATA_EL1` sysreg access. It validates normal and SP-based encodings, enforces the destination-register constraint for `ld64b` (even-numbered `x0`-`x22`), and checks missing-feature diagnostics. Study note: this file combines memory-op operand rules with a sysreg sidecar tied to the same feature.

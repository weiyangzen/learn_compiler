# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-xs.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-xs.s`
Extensive encoding and gating test for the XS extension. It covers new `dsb` barrier names (`oshnxs`, `synxs`, etc.), many `tlbi ...nxs` and range/outer-shareable variants, rejects invalid barrier encodings/names, and verifies `requires: xs` diagnostics when unsupported. Integration role is sizable because it touches barrier parsing, TLBI mnemonic tables, and feature gating together.

# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-persistent-memory.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-persistent-memory.s`
Single-instruction regression for persistent-memory cache maintenance `dc cvadp, x7`. It accepts the mnemonic with `+ccdp` or `+v8.5a` and rejects it otherwise. The file’s value is feature-gating, not operand-shape complexity.

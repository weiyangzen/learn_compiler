# Research: sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips32r2.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips32r2.s`
Negative test for MIPS32r2-only instructions while assembling for `mips3`; `di`, `ei`, `ext`, and `ins` must all produce the generic feature-disabled diagnostic. The file is intentionally minimal, so it isolates ISA-level feature gating from operand-shape issues; useful study note: LLVM keeps old ISA acceptance separate from target triple width and separate from parser aliasing.

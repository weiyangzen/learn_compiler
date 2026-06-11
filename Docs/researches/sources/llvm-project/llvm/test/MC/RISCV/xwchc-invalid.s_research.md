# Research: sources/llvm-project/llvm/test/MC/RISCV/xwchc-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xwchc-invalid.s`
Negative operand/range test for explicit `qk.c.*` `xwchc` mnemonics. It verifies immediate bounds for byte and halfword base-relative forms, mandatory `sp` base for `*sp` variants, and alignment/range constraints on `lhusp`/`shsp`. Integration role is parser diagnostics for the explicit compressed-instruction namespace. Risk: no feature-disabled mode is checked. Study note: this file complements `xwchc-compress.s` by showing the legal compressed domain directly rather than via auto-compression.

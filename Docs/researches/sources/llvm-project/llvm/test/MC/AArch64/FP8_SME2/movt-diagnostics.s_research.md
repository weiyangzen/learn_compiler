# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/movt-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/movt-diagnostics.s`
Negative coverage for `movt` under `+sme-lutv2`, checking that only `zt0` is accepted as the lookup-table register and that the `mul vl` indexed form only permits immediates `0..3`. This is parser-heavy: invalid bracket syntax, bad `mul` spelling, and bad immediate ranges are all expected to fail with stable text. It protects table-register syntax and immediate parsing more than encoding logic; study note: this file documents the accepted surface syntax for `zt0[...]`.

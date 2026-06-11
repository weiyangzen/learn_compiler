# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvzip-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvzip-invalid.s`
Purpose: Negative overlap and mask-alias tests for experimental zip/unzip vector instructions.
Important symbols/configuration: Uses `+experimental-zvzip`; checks `vzip.vv`, `vpaire.vv`, `vpairo.vv`, `vunzipe.v`, `vunzipo.v` for `vd`/source overlap and `vd=v0` with `v0.t`.
Dependencies/integration: Covers both ordinary source-group conflict and mask-register conflict for these permutation ops.
Risks/study notes: Distinguishes binary zip/pair ops from unary unzip ops, both subject to overlap rules.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvknhb.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvknhb.s`
Purpose: P670 scheduling test for SHA-2 vector ops, with one extra top-level worst-case probe before any `vsetvli`.

Important symbols/config: the opening standalone `vsha2ms.vv v4, v8, v12` is meant to assert worst-case default modeling (`RThroughput 12.00`). The rest sweeps legal `e32/e64` and LMUL values, showing `vsha2ms` becomes more expensive than `vsha2ch/cl` for `e64,m2+`.

Dependencies/integration: depends on default vtype assumptions in `llvm-mca` for the first instruction, plus normal P600 scheduler entries for the later explicit `vsetvli` cases. This makes it broader than the P400 counterpart.

Risks/study notes: the leading no-`vsetvli` case is easy to overlook but is the most fragile/interesting part of the file. It checks “worst case” fallback behavior, so changes in default RVV state handling could break this test even if explicit cases stay correct.

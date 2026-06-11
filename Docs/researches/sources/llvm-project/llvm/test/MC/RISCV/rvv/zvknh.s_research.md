# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvknh.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvknh.s`
Purpose: Positive coverage for SHA-2 vector instructions across two subextensions.
Important symbols/configuration: Uses `+zve32x,+zvknha` on `riscv32` and `+zve64x,+zvknhb` on `riscv64`; tests `vsha2ms.vv`, `vsha2ch.vv`, `vsha2cl.vv`.
Dependencies/integration: Interesting split: positive assembly is accepted under both `zvknha` and `zvknhb`, but negative diagnostics reference `Zvknha`.
Risks/study notes: Good place to inspect how LLVM models extension implication/aliasing between SHA-256-only and SHA-512-capable subsets.

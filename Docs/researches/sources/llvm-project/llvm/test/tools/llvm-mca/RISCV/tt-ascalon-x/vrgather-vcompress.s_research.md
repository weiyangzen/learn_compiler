# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vrgather-vcompress.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vrgather-vcompress.s`
- Purpose: tests two permutation-heavy vector ops, `vrgather.vv` and `vcompress.vm`, for SEW=`e32` and LMUL=`m1/m2/m4/m8`.
- Important symbols/config: one `vsetvli` per LMUL, then `vrgather.vv v5, v7, v8` and `vcompress.vm v4, v9, v0`; checks include both instruction tables and resource pressure.
- Dependencies: `llvm-mca`, `FileCheck`, Ascalon `AscalonFX` and `AscalonV`.
- Integration role: validates nontrivial vector-lane permutation/compression scheduling rather than arithmetic or memory behavior.
- Risks: costs are steep and non-linear, so even small backend changes will invalidate many expectations.
- Study notes: both instructions are modeled identically at each LMUL. Cost rises sharply with LMUL: `5/7/15/51` latency and `AscalonV[3/5/13/49]`, showing these are among the heaviest vector data-movement ops in this subset.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vshift-vmul.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vshift-vmul.s`
- Purpose: covers basic vector shifts (`vsll`, `vsrl`, `vsra`) and vector multiply/multiply-add (`vmul`, `vmadd`) on Ascalon-X.
- Important symbols/config: shifts are tested twice with `e32,m1` and `e32,mf4`; multiplies are tested at `e32,m8`. Forms include `.vv`, `.vx`, and immediate `.vi` where applicable.
- Dependencies: `llvm-mca`, `FileCheck`, Ascalon FX/vector resources.
- Integration role: provides a compact sanity check that common integer vector ALU ops are cheap while large-LMUL multiply family ops scale up.
- Risks: coverage is selective, not exhaustive; only one SEW is used, and multiply is only checked at `m8`, so this file is more spot-check than matrix test.
- Study notes: all shift variants are uniform here (`1` latency, `0.50` throughput, `AscalonFX,AscalonV`). `vmul`/`vmadd` at `m8` jump to latency `8` and `AscalonV[8]`, showing LMUL-driven vector occupancy.

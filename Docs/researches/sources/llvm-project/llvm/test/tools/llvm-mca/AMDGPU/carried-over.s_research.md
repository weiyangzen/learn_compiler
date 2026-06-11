# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/carried-over.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AMDGPU/carried-over.s`

- Purpose: single-iteration timeline test for dependency carry-over on packed vector and carry-out integer ops on `gfx942`.
- Important symbols: `v_pk_mov_b32`, `v_pk_add_f32`, `v_pk_mul_f32`, then `v_add_co_u32`, `v_sub_co_u32`, `v_add_u32`, `v_sub_u32`.
- Dependencies/config: `llvm-mca -mtriple=amdgcn -mcpu=gfx942 --timeline --iterations=1 --timeline-max-cycles=0`.
- Integration role: checks that packed VALU ops and `_co_` carry-producing ops are assigned correct uOp counts and mixed `HWSALU`/`HWVALU` pressure. The `e64` carry-out forms are modeled as `2 uOps`; the plain `e32` forms are `1`.
- Risks: the test relies on exact disassembly aliases (`_e64`, `_e32`) in the check output. It validates sequencing, but all waits are zero, so it is not a strong stress test for queue contention.
- Study notes: the interesting distinction is resource split: carry-out ops touch both scalar and vector execution resources, while packed/vector-only ops stay on `HWVALU`.

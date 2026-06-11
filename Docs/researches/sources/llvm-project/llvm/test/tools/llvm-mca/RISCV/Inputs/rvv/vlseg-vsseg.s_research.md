# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlseg-vsseg.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlseg-vsseg.s`
- Purpose: the largest visible memory corpus, covering segmented, strided-segmented, indexed unordered/ordered segmented loads/stores, plus fault-only-first segmented loads.
- Important symbols/config: uses `vsetvli zero, zero, ..., tu, mu`; families include `vlsegN`/`vssegN`, `vlssegN`/`vsssegN`, fault-only-first `vlsegNe*ff`, indexed unordered `vluxsegN`/`vsuxsegN`, and indexed ordered `vloxsegN`/`vsoxsegN` for segment counts `2` through `8`.
- Dependencies/integration: depends on base `a0`, stride `a1`, and index vectors `v16`; this file is the main segmented-memory opcode matrix for the RVV `llvm-mca` inputs.
- Risks/study notes: manual enumeration is especially brittle because legality changes with both `NFIELDS` and `SEW/LMUL`; the visible omissions of higher `LMUL` at larger segment counts show the matrix is constrained, but the rationale is not documented in-file; this is the best file to study register-group pressure and memory-form taxonomy together.

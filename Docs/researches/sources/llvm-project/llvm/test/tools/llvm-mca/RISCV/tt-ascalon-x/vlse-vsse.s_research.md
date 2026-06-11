# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vlse-vsse.s

Source group: `group-007080-c8f9f823ce1e`
Grouped report: `Docs/researches/groups/group-007080-c8f9f823ce1e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vlse-vsse.s`

Purpose: `llvm-mca` regression for strided vector memory ops on `tt-ascalon-x`, covering `vlse{8,16,32,64}.v` and `vsse{8,16,32,64}.v` across the same `SEW`/`LMUL` sweep.

Important symbols/configuration:
- `# RUN:` is the same `llvm-mca` + `FileCheck` pipeline, using `-instruction-tables=full`.
- Each test pair uses `vsetvli` plus a strided memory op with stride register `t0`: `vlse*.v v8, (a0), t0` / `vsse*.v v8, (a0), t0`.
- Checked opcode identifiers are `VLSE8_V` through `VLSE64_V` and `VSSE8_V` through `VSSE64_V`.
- Resource inventory matches the previous file; checked execution resources for these ops are again `AscalonLS` for memory and `AscalonV` for `VSETVLI`.

Dependencies/integration role:
- Depends on `llvm-mca` recognizing the `tt-ascalon-x` scheduler entries for strided vector accesses and emitting stable instruction metadata.
- Fits the RISCV `llvm-mca` test suite as a performance-model lock for strided accesses, complementing the unit-stride coverage in the other file.

Observed model behavior from checks:
- Strided loads and stores both have reciprocal throughput `0.33`, but latency scales more aggressively with `LMUL`: `2` at small LMUL, then `4`, `8`, `16` for `m2/m4/m8` cases.
- Unlike the unit-stride-store file, strided stores are not flat; `vsse*` mirrors `vlse*` latency scaling.
- `vsetvli` remains unchanged at 1 uOp, latency `1`, throughput `0.50`, consuming `AscalonVA/VB`.
- Per-iteration pressure is lower than the unit-stride/fault-only-first aggregate test: `14.67` on each LS lane and `22.00` on each vector lane.

Risks:
- Same brittleness to scheduling-model tuning and output-format changes.
- Coverage is broad across widths and LMULs, but shallow in semantics: no masked variants, no fault-only-first strided forms, no execution correctness checks.
- Because the file hardcodes exact latency tables, even small model improvements will require synchronized regeneration.

Study notes:
- The key comparison against `vle-vse-vlm.s` is that strided stores are modeled as materially more expensive than unit-stride stores.
- This file is a compact map of how `LMUL` expansion is expected to amplify `AscalonLS` latency for strided accesses on this target.

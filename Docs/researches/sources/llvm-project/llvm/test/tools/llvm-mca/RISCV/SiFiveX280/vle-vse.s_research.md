# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vle-vse.s

Source group: `group-007078-ab26bed3e78e`
Grouped report: `Docs/researches/groups/group-007078-ab26bed3e78e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vle-vse.s`
- Purpose: coverage matrix for X280 unit-stride vector loads/stores (`vle*`/`vse*`) plus mask loads/stores (`vlm.v`/`vsm.v`) across many `SEW`/`LMUL` settings.
- Important symbols/configuration: same `llvm-mca`/`FileCheck` harness as other X280 tests, with repeated `vsetvli zero, zero, ...` to pin the active `vtype` before each memory op. The checked summary fixes totals at 400 instructions and 1133 cycles.
- Visible dependency surface: X280 memory-side resources `VCQ`, `VL`, and `VS` dominate here; `vsetvli` still consumes `PipeA`.
- Integration role: validates that RVV memory scheduling scales with vector configuration. The checks show normal loads/stores get more expensive as `EEW` and/or `LMUL` rise, while mask load/store forms are effectively invariant in this model: `vlm.v` always checks as load latency 4 / throughput 2, and `vsm.v` as store latency 1 / throughput 2 regardless of surrounding `SEW`/`LMUL`.
- Risks: the legality matrix is handwritten and dense, so missing/extra cases are easy to introduce. This test will also churn if the load/store resource split (`VL` vs `VS`) or mask-memory modeling changes.
- Study notes: this is a good reference for how X280 distinguishes regular vector memory traffic from mask traffic. Regular `vle64`/`vse64` become very wide/slow at large `LMUL`, but `vlm`/`vsm` do not visibly scale with `vtype` in the checked model.

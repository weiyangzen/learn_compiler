# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/jump.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/jump.s`
- Purpose: control-transfer scheduling regression for direct jump, `jal`, `jalr`, and `ret` on `sifive-u74`.
- Important configuration: `RUN:` uses `-timeline -iterations=1`; checks expect 5 instructions, 200 total cycles, 5.0 throughput, and all pressure on `VLEN512SiFive7PipeB`.
- Dependencies: SiFive7 scheduling model and FileCheck.
- Integration role: verifies jump-family instructions are recognized and assigned the expected latency/resource characteristics.
- Risks: the timeline is truncated due to cycle limit, so only the first line is shown; this means the test is stronger on summary tables than on full visual schedule evolution.
- Study notes: the very high total-cycle count relative to instruction count stands out; whatever causes it is encoded in the model, and this test exists to pin that behavior.

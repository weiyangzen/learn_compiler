# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/div-fdiv.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/div-fdiv.s`
- Purpose: regression test for long-latency scalar divide pipelines on `sifive-u74`.
- Important configuration: `RUN:` uses `-mcpu=sifive-u74 -timeline -iterations=1`; body has only `div` and `fdiv.s`. Checks assert 67 total cycles, block throughput 65.0, and resource use of `VLEN512SiFive7IDiv` for `div` and `VLEN512SiFive7FDiv` for `fdiv.s`.
- Dependencies: llvm-mca SiFive7 scheduling data and FileCheck.
- Integration role: isolates divide-unit modeling so schedule-table regressions are obvious and not hidden by other instructions.
- Risks: only one integer and one FP divide form are tested; no dependency chain or overlap case is exercised beyond sequential issue.
- Study notes: the timeline shows the FP divide starting much later, making this a useful reference for serialized long-latency resource occupation in llvm-mca output.

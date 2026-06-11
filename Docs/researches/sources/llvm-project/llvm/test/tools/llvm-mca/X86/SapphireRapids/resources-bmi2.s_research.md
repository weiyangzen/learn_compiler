# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-bmi2.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-bmi2.s`
BMI2 coverage for `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`, again split by width and reg/mem forms. The key configuration is Sapphire Rapids’ differentiated modeling of `mulx` (heavier, especially 32-bit) versus the mostly 1-uOp shift/extract family, plus load/store port accounting for memory operands. Study note: `rorx` is the only group here with 1-cycle latency and `0.50` throughput, making it a useful sanity anchor.

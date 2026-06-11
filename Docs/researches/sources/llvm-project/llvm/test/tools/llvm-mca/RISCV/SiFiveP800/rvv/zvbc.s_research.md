# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvbc.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvbc.s`
- Purpose: verifies SiFiveP800 modeling of `Zvbc` carry-less multiply vector ops, restricted to legal `e64` forms.
- Important symbols/config: comment states “These instructions only work with e64”; tests `vclmul{,h}.{vv,vx}` at LMUL `m1/m2/m4/m8`; checks opcode names `VCLMUL_*` and `VCLMULH_*`.
- Dependencies/integration: driven by `llvm-mca ... -instruction-tables=full` and `FileCheck`; uses same P800 vector arithmetic resource model as other RVV tests.
- Risks/study notes: no negative legality coverage here, only performance-model coverage; throughput scales linearly with LMUL, suggesting the scheduler treats these ops as standard vector arithmetic rather than a dedicated crypto pipe.

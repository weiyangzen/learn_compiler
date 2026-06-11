# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvknhb.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvknhb.s`
- Purpose: tests SHA-256 vector crypto (`Zvknhb`) timing/resource behavior on P800, including a worst-case baseline before any explicit `vsetvli`.
- Important symbols/config: first bare `vsha2ms.vv` is documented as worst case (`LMUL=8`, `SEW=64`); then `vsha2ms/ch/cl.vv` are checked for `e32/e64` and LMUL `m1..m8`.
- Dependencies/integration: unlike most P800 RVV tests, these ops consume `SiFiveP800VEXQ0` plus `SiFiveP800VectorArith` and have latency 3 rather than 2.
- Risks/study notes: absence of an initial `vsetvli` intentionally tests fallback behavior; backend changes to default LMUL/SEW inference will break the first block immediately.

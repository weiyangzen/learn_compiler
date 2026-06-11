# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvbb.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvbb.s`
- Purpose: `llvm-mca` regression for SiFive P870/P800 RVV `Zvbb` instructions plus `vwsll*`, checking instruction-table modeling, per-op resources, and LMUL/SEW scaling.
- Important symbols/config: `RUN: llvm-mca -mtriple=riscv64 -mcpu=sifive-p870 -iterations=1 -instruction-tables=full`; repeated `vsetvli` across fractional and integer LMULs; explicit “Show SEW does not matter” block; `CHECK` asserts opcode names like `VANDN_VV`, `VBREV8_V`, `VROR_VI`, `VWSLL_VI`.
- Dependencies/integration: depends on llvm-mca comment/check format, `FileCheck`, and SiFiveP800 scheduling resources (`SiFiveP800VectorArith`, `SiFiveP800VEXQ0/1`, integer resources for `vsetvli`).
- Risks/study notes: this is broad coverage but brittle because every latency/throughput/resource number is pinned; it documents that most ops are SEW-invariant while throughput scales with LMUL (`[2]`, `[4]`, `[8]` resource multipliers).

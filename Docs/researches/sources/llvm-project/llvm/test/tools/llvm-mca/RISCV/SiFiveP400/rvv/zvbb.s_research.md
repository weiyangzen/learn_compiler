# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvbb.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvbb.s`
Purpose: exercises `Zvbb` vector bit-manipulation instructions on SiFive P470 (`-mcpu=sifive-p470`), across several `SEW/LMUL` settings, including a “SEW does not matter” check.

Important symbols/config: tests `vandn`, `vbrev`, `vbrev8`, `vrev8`, `vclz`, `vctz`, `vcpop`, `vrol`, `vror`, and `vwsll`. Checks include overall block metrics, per-instruction latencies/throughputs, and P400 resource pressure on `SiFiveP400VEXQ0`. `vsetvli` has 1-cycle latency and side effects; most vector ops are 2-cycle latency.

Dependencies/integration: depends on RVV+Zvbb assembler support and the P400 scheduler model. The file links ISA subsets to backend resource modeling rather than functional execution.

Risks/study notes: the test shows SEW invariance for many ops but throughput scaling with LMUL, and `vcpop`/`vwsll` use slightly special cases at high LMUL because destination/source grouping changes. Good file for studying how P400 treats many Zvbb ops as a single vector execution class.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvbb.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvbb.s`
Purpose: P670 counterpart of the P400 `Zvbb` test, validating vector bitmanip scheduling on SiFive P600-class hardware (`-mcpu=sifive-p670`).

Important symbols/config: same opcode coverage as the P400 file, but checks P600-specific dispatch width (`4`) and resource table (`SiFiveP600VEXQ0`, richer scalar queues, split `LDST`). Most ops keep 2-cycle latency at low LMUL, but several become 4- or 8-cycle latency at large LMUL; `vcpop` and `vwsll` keep lower latency growth than the rest.

Dependencies/integration: tied to P600 scheduler metadata rather than P400’s. This side-by-side structure lets LLVM verify that identical ISA instructions map differently across microarchitectures.

Risks/study notes: similarity to the P400 file makes copy/paste drift a risk, but the expected numbers are not identical. The notable study point is that P600 keeps the same block throughput as P400 here despite a wider dispatch width, implying vector execution remains the dominant limiter.

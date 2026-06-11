# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvksh.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvksh.s`
Purpose: covers P470 scheduling for `Zvksh` SM3 vector instructions `vsm3me.vv` and `vsm3c.vi`.

Important symbols/config: only `e32` is used. `vsm3me.vv` has longer latency (`6`) than `vsm3c.vi` (`3`), and `vsm3c.vi` throughput scales more gently at low LMUL before reaching `4.00` at `m8`.

Dependencies/integration: validates vector SM3 decode and scheduler entries on P400. It is one of the few visible files where two instructions in the same extension clearly differ in both latency and throughput.

Risks/study notes: because only two instructions are present, it is a focused regression test, not broad extension coverage. The split between message-expansion and round-function cost is the main study value.

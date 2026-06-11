# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvkg.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvkg.s`
Purpose: validates P470 scheduling for `Zvkg` crypto/GCM helpers `vghsh.vv` and `vgmul.vv`.

Important symbols/config: the file intentionally contrasts slow `e8/e16` cases (`RThroughput 8.00`) with faster `e32`/higher-width regimes, then adds an `e64,m4` “SEW does not matter” confirmation. Block metrics and resource pressure show exclusive use of `SiFiveP400VEXQ0`.

Dependencies/integration: covers RISC-V vector crypto instruction recognition plus P400 performance modeling. It is a compact counterpart to larger bitmanip/AES/SHA suites.

Risks/study notes: only two instructions are covered, so it validates a narrow slice of `Zvkg`. The striking SEW discontinuity is the important study point: scheduler cost depends on element width, not just LMUL.

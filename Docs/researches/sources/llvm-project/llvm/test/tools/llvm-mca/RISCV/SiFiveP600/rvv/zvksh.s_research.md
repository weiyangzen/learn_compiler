# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvksh.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvksh.s`
Purpose: P670 scheduling test for SM3 vector ops `vsm3me.vv` and `vsm3c.vi`.

Important symbols/config: same structure as P400: `e32` only, `vsm3me.vv` latency `6`, `vsm3c.vi` latency `3`, and LMUL-dependent throughput with `vsm3c.vi` cheaper than `vsm3me.vv` at several settings. Resource pressure is concentrated on `SiFiveP600VEXQ0`.

Dependencies/integration: covers P600-specific scheduler expectations for the SM3 extension while keeping identical source-level opcode coverage to P400.

Risks/study notes: the nearly identical expected numbers across P400/P600 mean this is mainly guarding against accidental backend regressions rather than documenting major architectural differences. The useful study contrast is still between the two SM3 instructions, not between cores.

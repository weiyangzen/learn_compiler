# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvksed.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP400/rvv/zvksed.s`
Purpose: validates P470 scheduling for `Zvksed` SM4 vector crypto instructions.

Important symbols/config: tests `vsm4k.vi`, `vsm4r.vv`, and `vsm4r.vs`, only at `e32`. All three have 3-cycle latency and LMUL-scaled throughput up to `8.00` at `m8`; resource pressure lands on `SiFiveP400VEXQ0`.

Dependencies/integration: depends on vector SM4 instruction decode plus P400 scheduling data. Like other files in this directory, it uses `llvm-mca`+`FileCheck` instead of execution.

Risks/study notes: narrow SEW coverage is intentional, reflecting visible ISA legality. The file mostly checks that all three SM4 operations stay in the same scheduling bucket.

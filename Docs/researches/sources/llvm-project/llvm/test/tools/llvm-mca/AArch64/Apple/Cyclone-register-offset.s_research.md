# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Apple/Cyclone-register-offset.s

Source group: `group-007008-08d352eee254`
Grouped report: `Docs/researches/groups/group-007008-08d352eee254_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Apple/Cyclone-register-offset.s`

- Purpose: `llvm-mca` regression for Apple Cyclone load-addressing modes, comparing immediate offset versus register-offset addressing on `ldr`.
- Important configuration: `RUN: llvm-mca -march=aarch64 -mcpu=cyclone -resource-pressure=false < %s | FileCheck %s`. Like the previous file, it checks summary and per-instruction metrics without resource-pressure detail.
- Important symbols/data: three `ldr` forms are tested: immediate offset `ldr x7, [x1, #8]`, register offset `ldr x6, [x1, x2]`, and sign-extended register offset `ldr x4, [x1, x2, sxtx]`. The checks model immediate-offset load at 1 uOp / latency 4 / throughput 0.50, while both register-offset forms cost 2 uOps / latency 5 / throughput 0.50.
- Dependencies/integration role: depends on `llvm-mca`, the Cyclone AArch64 scheduling model, and MC parsing/printing. Its role is to pin the extra address-generation cost of register-offset loads on Cyclone.
- Risks: narrow sample size means only these exact addressing families are covered; any MC printer spelling change or scheduler rebalance will break the test even if behavior change is minor.
- Study notes: the useful comparison is that Cyclone’s model charges an extra uOp and one extra cycle of latency for register-based address computation, but not extra reciprocal throughput, which suggests address generation is serialized into the op cost more than it is into steady-state issue rate.

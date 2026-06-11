# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSpacemitX60.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSpacemitX60.td`
- Purpose: detailed dual-issue in-order scheduling model for SpacemiT X60, including extensive RVV support derived from C908 documentation plus experiments on real hardware.
- Important symbols/configuration: `SpacemitX60Model` sets `IssueWidth=2`, `MicroOpBufferSize=0`, `LoadLatency=3`, `MispredictPenalty=9`. The file defines many reusable helper classes for LMUL-indexed lookup and scaling (`GetLMULValue`, `ConstValueUntilLMULThenDouble*`, `Get4458Latency`, `Get461018Latency`, etc.), plus RVV-specific helpers like `SMX60GetVLMAX` and `SMX60SegmentedLdStCycles`.
- Dependencies: depends heavily on shared RVV scheduler infrastructure (`SchedMxList*`, `SchedSEWSet`, `LMUL*`/`LMULSEW*` multiclasses, sched read/write names). It also uses `SchedWriteVariant` with `TII->isVRegCopy` to special-case `COPY`.
- Integration role: models scalar IEU/FP/LSU resources and a split vector subsystem (`SMX60_VLS`, `SMX60_VIEU`, `SMX60_VFP`). The vector sections are the core of the file: most RVV costs are derived through helper formulas rather than flat constants.
- Risks: many comments admit grouped worst-case modeling, TODOs to split instruction families by SEW or variant, and some unconfirmed latencies from datasheets. The `COPY` handling is intentionally nonstandard to avoid hiding vector live-in copies from the scheduler.
- Study notes: this file’s logic is in the helpers, not the `defm` lines. Read the latency helper classes first, then inspect where each one is reused for ALU, mul/div, narrowing/widening, reductions, gather/compress, and vector FP.

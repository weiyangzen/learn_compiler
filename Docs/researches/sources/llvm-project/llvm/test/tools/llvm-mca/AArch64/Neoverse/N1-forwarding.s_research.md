# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N1-forwarding.s

Source group: `group-007034-00d98f2676e8`
Grouped report: `Docs/researches/groups/group-007034-00d98f2676e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/N1-forwarding.s`
Purpose: targeted forwarding/producer-consumer latency test for selected Neoverse N1 instruction patterns. Unlike the previous file, this one embeds the instruction sequences directly and checks timeline behavior, wait times, and block throughput for short dependency chains.

Important symbols/configuration:
- `RUN: llvm-mca -mtriple=aarch64 -mcpu=neoverse-n1 -mattr=+fp16fml --instruction-info=0 --resource-pressure=0 --timeline --timeline-max-iterations=2`.
- `LLVM-MCA-BEGIN/END` markers split the file into named regions: `madd`, `fmadd`, `smaddl`, `saba`, `mla`, `sadalp`, `ssra`, `fmla`, `fmlal`, `crc32`, `smulh`.
- Each region intentionally reuses destination registers (`x0`, `d0`, `v0`) to force dependency chains and expose forwarding distance.
- `+fp16fml` is required so FP16 fused multiply-add long instructions like `fmlal` are accepted and modeled.

Dependencies/integration role:
- Depends on `llvm-mca` region parsing, the N1 scheduler/forwarding model, and `FileCheck`.
- Serves as a microarchitectural regression test for when dependent operations can issue, not just their standalone latency. The timeline rows and average scheduler wait times are the key artifact.

Risks:
- The checks are sensitive to small scheduler or forwarding-model adjustments; even valid tuning can change total cycles and queue wait lengths.
- Timeline output is presentation-heavy, so formatting changes in `llvm-mca` can break the test independently of model correctness.
- The file only samples a handful of dependency motifs; it does not prove all forwarding paths on N1.

Study notes:
- The contrast between regions is the point: `smaddl` and `crc32` chains retire much faster than `madd`/`smulh`, while `fmlal` is especially expensive despite the same high-level dependency shape.
- `timeline-max-iterations=2` keeps the visual schedule small, but the checked summaries still report 100 iterations, so the file validates both steady-state throughput and a readable two-iteration dependency trace.
- Zeroed `instruction-info` and `resource-pressure` keep the output focused on forwarding/timeline behavior rather than instruction tables.

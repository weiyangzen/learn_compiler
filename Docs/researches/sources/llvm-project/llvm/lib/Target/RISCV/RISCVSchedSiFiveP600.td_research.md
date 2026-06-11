# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP600.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP600.td`
- Purpose: defines the LLVM TableGen scheduling model for SiFive P600, especially a large RVV/RVV-crypto cost model layered on top of scalar integer, FP, memory, and branch resources.
- Important symbols/configuration: `SiFiveP600Model` sets `IssueWidth=4`, `MicroOpBufferSize=192`, `LoadLatency=4`, `MispredictPenalty=9`, and a long `UnsupportedFeatures` list. Helper classes such as `SiFiveP600GetLMulCycles`, `SiFiveP600GetVLMAX`, `SiFiveP600StridedLdStLatency`, and many reduction/slide/crypto latency classes encode LMUL/SEW-specific behavior.
- Dependencies: relies heavily on shared RISC-V scheduler metaprogramming not shown here: `SchedMxList*`, `SchedSEWSet`, `LMULWriteResMX`, `LMULSEWWriteResMXSEW`, `LMULReadAdvance*`, `LargestLMUL`, `SmallestSEW`, `UnsupportedSched*`, and sched read/write names like `WriteVIALUV`.
- Integration role: this is one of LLVM’s per-microarchitecture scheduling tables consumed by TableGen to generate machine scheduling data for instruction selection, machine scheduling, and heuristics. It maps scalar ops to named ports and builds dense RVV coverage, including special `InstRW` overrides for widening pseudos and `VANDN`.
- Risks: `CompleteModel = false`; several comments admit exegesis-derived or approximate numbers, with explicit `FIXME`s around crypto latencies and load/store modeling. There are many special cases where one write class groups several instructions under worst-case latency, which can hide per-op differences.
- Study notes: P600 is unusually rich in vector detail. Pay attention to the split between `VEXQ0` and `VEXQ1`, the dedicated mask/crypto handling, and the helper classes for reductions/slides/divides; those encode the real design intent more than the raw `defm` expansions.

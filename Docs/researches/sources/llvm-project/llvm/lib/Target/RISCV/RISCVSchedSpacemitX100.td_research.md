# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSpacemitX100.td

Source group: `group-006575-a0e5a8c46d97`
Grouped report: `Docs/researches/groups/group-006575-a0e5a8c46d97_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSpacemitX100.td`
- Purpose: scalar-only scheduling model for the SpacemiT X100 processor.
- Important symbols/configuration: `SpacemitX100Model` uses `IssueWidth=4`, `MicroOpBufferSize=192`, `LoadLatency=3`, `MispredictPenalty=9`, `CompleteModel=0`, and marks vector plus several crypto extensions unsupported. Resources are modeled as queue-like `ProcResource`s (`SMTX100_IQ0/1`, `BQ`, `LSQ`, `FQ0/1`) with comments explaining queue splitting to approximate accept bandwidth.
- Dependencies: uses only standard scalar sched classes and unsupported-extension multiclasses from the common RISC-V TableGen framework; there is no RVV helper machinery here because `HasVInstructions` is unsupported.
- Integration role: feeds LLVM’s scheduler with an approximate queue/resource model for integer, LSU, FP, atomics, Zfa scalar ops, and bitmanip on X100. The queue sizing comments matter because the model is trying to capture frontend/queue throughput, not just execution latency.
- Risks: several latencies are explicitly worst-case placeholders (“not sure worst case latency now” for atomics, wide ranges for div/sqrt). `CompleteModel=0` means the backend should not treat it as exhaustive.
- Study notes: this file is a good contrast with vector-heavy models: it is mostly direct `WriteRes` mappings, and its main nuance is queue/buffer modeling rather than opcode-specific specialization.

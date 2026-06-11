# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedMIPSP8700.td

Source group: `group-006574-553f6b7ee259`
Grouped report: `Docs/researches/groups/group-006574-553f6b7ee259_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedMIPSP8700.td`
- Purpose: scheduling model for the MIPS P8700 RISC-V processor, with separate issue queues/pipelines for ALU, AGQ/branch/load-store, integer mul/div, and FP short/long pipes.
- Important symbols/configuration: `MIPSP8700Model` is 4-issue with a 96-entry micro-op buffer, `LoadLatency = 4`, `MispredictPenalty = 8`. Resource topology is more structural than the generic model: `p8700ALQ`, `p8700AGQ` with `p8700IssueAL2/CTI/LSU` as supers, plus separate `p8700GpDiv`, `p8700GpMul`, `p8700FPQ`, `p8700IssueFPUS/FPUL`, `p8700FpuApu`, `p8700FpuLong`.
- Scalar scheduling details: integer ALU and bitmanip mostly map to `p8700WriteEitherALU`; load/store and atomics use the LSU issue resource; FP conversions/adds use the long FP issue path while sign/min/max/cmp/classify use the short FP path. FP div/sqrt occupy both an issue pipe and a long functional unit with multi-cycle `ReleaseAtCycles`.
- Dependencies: depends on shared RISCV `Write*`/`Read*` ids and `UnsupportedSched*` definitions. No local vector helper infrastructure is present.
- Integration role: models a more queue-aware OOO-ish backend than the generic file, especially for distinguishing issue slots vs functional resources in integer and FP subsystems.
- Risks: RVV is entirely unsupported (`UnsupportedSchedV`), as are several scalar extensions (`Zbc`, `Zbs`, `Zbkb`, `Zbkx`, `Zfa`, `Zfhmin`, `Zabha`). FP64 div/sqrt differ from FP32 in resource usage (`p8700IssueFPUL` vs `p8700FpuLong`), which is subtle and worth verifying against hardware docs if behavior looks odd.
- Study notes: pay attention to the use of `Super` resources and `ProcResGroup`; this file models front-end issue constraints and execution-unit contention separately, unlike the simpler Rocket model.

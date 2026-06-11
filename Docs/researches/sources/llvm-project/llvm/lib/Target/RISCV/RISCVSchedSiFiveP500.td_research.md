# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP500.td

Source group: `group-006574-553f6b7ee259`
Grouped report: `Docs/researches/groups/group-006574-553f6b7ee259_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedSiFiveP500.td`
- Purpose: schedule model for SiFive P500, a scalar-only sibling of P400 with two FP execution pipelines and no RVV scheduling.
- Important symbols/configuration: `SiFiveP500Model` matches P400’s front-end numbers (`IssueWidth = 3`, `MicroOpBufferSize = 96`, `LoadLatency = 4`, `MispredictPenalty = 9`) but defines a different resource mix: three integer queues, two FP queues, one load, one store, plus serialized int/FP divide resources.
- Scalar resource mapping: integer ALU ops are 1-cycle on `SiFiveP500IntArith`; mul/cpop share `SiFiveP500MulI2F`; div/rem occupy both `MulI2F` and `SiFiveP500Div`; FP arithmetic uses the `SiFiveP500FloatArith` group; FP div/sqrt pin `SiFiveP500FEXQ1` plus `SiFiveP500FloatDiv`; conversion traffic is split between integer-to-float and float-to-integer paths.
- Dependencies: only common RISCV write/read IDs and unsupported-extension multiclasses. No local helper classes or schedule variants beyond the custom `P500WriteCMOV` and `COPY` `InstRW`.
- Integration role: tuned scalar schedule for the P500 microarchitecture, likely intended as the non-vector complement to the richer P400 model.
- Risks: vector support is entirely absent (`UnsupportedSchedV`), as are several extensions (`Zabha`, `Zbc`, `Zbs`, `Zbkb`, `Zbkx`, `SFB`, `Zfa`, `Zvk`, `Xsf`). Because `CompleteModel = false`, backend scheduling still falls back in uncovered cases.
- Study notes: compare directly against P400 to see which structure is shared and what was removed. The main architectural distinction visible here is dual FP arithmetic capacity and the absence of all RVV/vector-crypto machinery.

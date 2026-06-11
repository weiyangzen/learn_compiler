# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver2.td

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver2.td`
Purpose: TableGen machine model for AMD Zen 2 used by the X86 backend’s scheduler and instruction-cost heuristics. It defines core pipeline resources, register files, load-use latencies, and large `WriteRes`/`InstRW` mappings from X86 scheduling classes and instruction regexes to Zen 2 execution behavior.

Important symbols/configuration: `Znver2Model` sets `IssueWidth = 4`, `MicroOpBufferSize = 224`, `LoadLatency = 4`, `MispredictPenalty = 17`, and notably `CompleteModel = 0`. Resources are split into `Zn2ALU*`, `Zn2AGU*`, `Zn2FPU*`, plus grouped schedulers (`Zn2ALU`, `Zn2AGU`, `Zn2FPU`), PRFs (`Zn2IntegerPRF`, `Zn2FpuPRF`), and `Zn2RCU`. The helper multiclasses `Zn2WriteResPair` and `Zn2WriteResFpuPair` centralize register-vs-folded-load scheduling. `ReadAdvance` entries encode integer and vector load-use timing and integer/FPU crossing.

Dependencies/integration: relies on LLVM TableGen scheduling primitives (`SchedMachineModel`, `ProcResource`, `WriteRes`, `InstRW`, `SchedAlias`, `ReadAdvance`) and on X86-defined scheduling classes such as `WriteALU`, `WriteVecALU`, `WriteFAdd`, etc. This file is consumed by the X86 backend when targeting `znver2`.

Risks: the model explicitly declares itself incomplete, so uncovered instructions fall back to less precise heuristics. Many instructions are bucketed as `WriteMicrocoded` with synthetic latency 100, and AVX-512/ZMM classes are mostly marked unsupported. Regex-based `InstRW` overrides are dense and easy to desynchronize from opcode naming.

Study notes: the file has three layers worth tracking separately: hardware resources, reusable folded-load helpers, and instruction-specific mappings. The zero/dependency-breaking tables at the end are important because they affect both scheduling and dependency analysis, not just latency tables.

# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver3.td

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver3.td`
Purpose: full Zen 3 scheduling model for LLVM X86, covering integer, floating-point, and load-store pipelines with more explicit structure than the Zen 2 file.

Important symbols/configuration: `Znver3Model` raises dispatch to `IssueWidth = 6`, sets `MicroOpBufferSize = 256`, `LoopMicroOpBufferSize = 96`, `LoadLatency = 4`, `VecLoadLatency = 7`, `StoreLatency = 1`, `MispredictPenalty = 13`, and `CompleteModel = 1`. The model separates integer resources (`Zn3ALU*`, `Zn3BRU*`, `Zn3AGU*`), FP resources (`Zn3FP*`, `Zn3FP45`), and LSU resources (`Zn3LSU`, `Zn3Load`, `Zn3Store`). Helper multiclasses `__zn3WriteRes*` and `Zn3WriteRes*Pair` standardize resource accounting, including folded loads via `Zn3Load`/`Zn3FPLd01`. PRFs (`Zn3IntegerPRF`, `Zn3FpPRF`) model move elimination limits. `IsOptimizableRegisterMove` and zero-idiom `SchedWriteVariant`s encode zero-cycle moves/dependency breaking.

Dependencies/integration: depends on the same X86 scheduling class universe as Zen 2, but also on more advanced scheduler predicates such as `MCSchedPredicate`, `ZeroIdiomPredicate`, `CheckSameRegOperand`, and LEA-shape predicates. It is the backend’s scheduling source for `znver3`.

Risks: several entries are still marked `FIXME` or documented as not measured by `llvm-exegesis`; scheduler groupings collapse hardware schedulers into larger `ProcResGroup`s, which is practical but not perfectly structural. AVX-512/ZMM write classes are still mostly unsupported here, so this file is clearly pre-Zen4 in vector-width coverage.

Study notes: compared to Zen 2, the important architectural shift is explicit modeling of LSU queues and move-elimination behavior. The zero-cycle move and zero-idiom sections are especially relevant when studying why some register copies disappear from the scheduler’s view.

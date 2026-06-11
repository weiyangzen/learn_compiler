# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleBdVer2.td

Source group: `group-006633-e429ab9484ab`
Grouped report: `Docs/researches/groups/group-006633-e429ab9484ab_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleBdVer2.td`
Purpose: Scheduling model for AMD bdver2/Piledriver. It covers integer, load/store, FP, SIMD, zero-idiom handling, and a large set of opcode-specific exceptions for LLVM’s X86 scheduler and cost heuristics.

Important symbols/configuration: `BdVer2Model` sets `IssueWidth = 4`, `MicroOpBufferSize = 128`, `LoadLatency = 4`, `MispredictPenalty = 20`, `PostRAScheduler = 1`, `CompleteModel = 0`. The machine is split into integer resources (`PdEX0/1`, `PdAGLU01`, `PdDiv`, `PdMul`, `PdBranch`) and FP/SIMD resources (`PdFPU0..3`, `PdFPFMA`, `PdFPMMA`, `PdFPCVT`, `PdFPXBR`, `PdFPMAL`, `PdFPSTO`). Queue/PRF/retire modeling is explicit via `PdRCU`, `PdIntegerPRF`, `PdFpuPRF`, `PdLoadQueue`, `PdStoreQueue`. Helper multiclasses `PdWriteRes`, `__pdWriteResPair`, `PdWriteResExPair`, `PdWriteResXMMPair`, and `PdWriteResYMMPair` centralize folded-load expansion.

Dependencies/integration role: This model relies heavily on shared X86 sched abstractions plus scheduler predicates like `CheckImmOperand_s`, `ZeroIdiomPredicate`, `IsThreeOperandsLEAFn`, `CheckAny`, and `SchedWriteVariant`. It integrates by assigning resource/latency/uop data to abstract `Write*` classes and then refining specific opcodes with `InstRW` when generic class modeling is insufficient.

Risks: The file documents uncertainty directly: reorder buffer sizing is “a good guess,” some MXCSR handling is copy-pasted, and several comments mark FIXME cases. `ReadAdvance<ReadInt2Fpu, -10>` and numerous specialized variants mean cross-domain and conditional behavior are encoded indirectly and are easy to misread. The file is broad and incomplete at the same time, so unsupported or under-modeled opcodes can silently fall back to defaults.

Study notes: The most important structural idea is that Piledriver has split integer and shared FP scheduling domains, and the helper multiclasses encode different folded-load penalties for integer, XMM, and YMM forms. The later sections are not just exceptions; they encode real microarchitectural quirks such as slow `LEA`, special `CMOV` memory conditions, zero-idiom elimination, and dep-breaking classification. Reading the helper multiclasses and the `SchedWriteVariant` blocks first makes the opcode tables easier to interpret.

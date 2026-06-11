# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleSLM.td

Source group: `group-006633-e429ab9484ab`
Grouped report: `Docs/researches/groups/group-006633-e429ab9484ab_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleSLM.td`
Purpose: Scheduling model for Intel Silvermont. It represents a small out-of-order Atom successor with reservation-station style resources, simple helper machinery for folded loads, and many unsupported wide-vector features.

Important symbols/configuration: `SLMModel` sets `IssueWidth = 2`, `MicroOpBufferSize = 32`, `LoadLatency = 3`, `MispredictPenalty = 10`, `LoopMicroOpBufferSize = 10`, `PostRAScheduler = 1`, `CompleteModel = 0`. Core resources are reservation stations `SLM_IEC_RSV0/1`, `SLM_FPC_RSV0/1`, `SLM_MEC_RSV`, plus grouped `SLM_IEC_RSV01`, `SLM_FPC_RSV01`, and long-latency units `SLMDivider`, `SLMFPMultiplier`, `SLMFPDivider`. `SLMWriteResPair` is the central helper for reg/folded-memory forms.

Dependencies/integration role: Like the other files, it plugs into LLVM’s shared X86 scheduling framework via `WriteRes`, `ReadAdvance`, `InstRW`, and `X86WriteResUnsupported`. It mainly maps abstract sched classes to Silvermont resources and only occasionally falls back to opcode-specific `InstRW` groups for legacy/MMX/SSE corner cases.

Risks: Coverage is intentionally partial; most AVX/YMM-era classes are unsupported, and the header explicitly says SSE4 is unimplemented. Several comments admit under-modeling, such as complex `LEA` not being properly distinguished and `WriteSETCCStore` still marked with FIXME questions. Because the file is comparatively compact, those omissions matter more: unsupported or simplified classes will rely on defaults more often.

Study notes: This file is structurally simpler than the AMD models. Start with `SLMWriteResPair`, then scan the abstract `Write*` assignments, then the “Remaining SLM instrs” section where opcode-specific overrides for `PADDQ`, `PCMPEQQ`, and `PCMPGTQ` live. A recurring theme is that Silvermont supports 128-bit SIMD reasonably but largely declines to model 256-bit instructions, so unsupported markers are as informative as supported ones.

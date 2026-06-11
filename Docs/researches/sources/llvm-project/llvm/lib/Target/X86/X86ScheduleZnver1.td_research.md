# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver1.td

Source group: `group-006633-e429ab9484ab`
Grouped report: `Docs/researches/groups/group-006633-e429ab9484ab_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver1.td`
Purpose: Scheduling model for AMD Zen 1. It is both a generic class mapping and a substantial opcode-override file, covering scalar/vector scheduling, PRFs, retire control, zero idioms, and a large body of regex-based `InstRW` refinements.

Important symbols/configuration: `Znver1Model` sets `IssueWidth = 4`, `MicroOpBufferSize = 192`, `LoadLatency = 4`, `MispredictPenalty = 17`, `HighLatency = 25`, `PostRAScheduler = 1`, `CompleteModel = 0`. Core resources are `ZnALU0..3`, `ZnAGU0..1`, `ZnFPU0..3`, grouped into scheduler-visible sets like `ZnALU`, `ZnAGU`, `ZnFPU`, `ZnFPU013`, `ZnFPU12`, etc. `ZnIntegerPRF`, `ZnFpuPRF`, and `ZnRCU` model rename/retire capacity. The main helper multiclasses are `ZnWriteResPair` for integer-style folded loads and `ZnWriteResFpuPair` for FP/vector-style folded loads.

Dependencies/integration role: This file depends on the common X86 sched write taxonomy plus a wide set of opcode regexes and dependency-breaking predicates. Its integration role is larger than in the other files because it mixes class-based scheduling with many `InstRW` overrides for legacy/x87 ops, SHA, SSE4A, gathers, broadcast/extract/insert operations, and conversion instructions that need different Zen-specific modeling than the generic `Write*` classes express.

Risks: The file openly contains known inaccuracies and shortcuts. Several aliases are marked “TODO” or “definitely wrong but matches what the instregex did,” especially around `IMUL` load/immediate variants. Many instructions are treated as `WriteMicrocoded`, which is safe but coarse. Because this file combines generic class mapping with a large regex layer, later opcode renames or class changes can easily desynchronize the model.

Study notes: Read this in two passes. First pass: understand the resource topology and the two helper multiclasses. Second pass: focus on the regex-based `InstRW` sections, because that is where Zen-specific reality diverges from generic `Write*` class assumptions. The x87 block and the conversion/broadcast/extract sections are especially dense and show how LLVM uses opcode-level overrides when the abstract sched-class vocabulary is not fine-grained enough.

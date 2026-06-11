# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleAtom.td

Source group: `group-006633-e429ab9484ab`
Grouped report: `Docs/researches/groups/group-006633-e429ab9484ab_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleAtom.td`
Purpose: TableGen scheduling model for in-order Intel Atom-class cores (Bonnell/Saltwell). It defines scheduler-visible issue width, port usage, latencies, and per-instruction-class overrides for the LLVM X86 backend.

Important symbols/configuration: `AtomModel` sets `IssueWidth = 2`, `MicroOpBufferSize = 0` to model in-order behavior, `LoadLatency = 3`, `LoopMicroOpBufferSize = 10`, `PostRAScheduler = 1`, `CompleteModel = 0`. Core resources are `AtomPort0`, `AtomPort1`, and grouped `AtomPort01`. `AtomWriteResPair` is the main helper that emits register and folded-memory `WriteRes` variants with separate ports, latencies, release cycles, and uop counts.

Dependencies/integration role: This file depends on generic X86 scheduling classes and predicates such as `X86FoldableSchedWrite`, `WriteRes`, `InstRW`, `SchedAlias`, `ReadAdvance`, and many `Write*` abstract sched classes defined elsewhere in the backend. It is integrated by binding `let SchedModel = AtomModel in { ... }`, so instruction selection/scheduling can map opcodes and sched classes to Atom-specific resource usage.

Risks: The model is explicitly incomplete (`CompleteModel = 0`), and many modern ops are marked unsupported (`X86WriteResUnsupported` / `X86WriteResPairUnsupported`), especially AVX/FMA/BMI-era classes. Large manual `InstRW` regex blocks and many one-off `SchedWriteRes` definitions are easy to drift from opcode naming or real hardware behavior. Some comments note approximations rather than measured truth.

Study notes: The main pattern is “generic sched class first, opcode-specific correction second.” Read `AtomWriteResPair` first, then scan the large arithmetic/FP/vector blocks, then the “Special Cases” section where exact opcodes override generic classes. Atom is notably asymmetric: many folded-memory forms are forced onto `AtomPort0`, and special cases encode a lot of legacy/x87 behavior that the generic classes do not capture.

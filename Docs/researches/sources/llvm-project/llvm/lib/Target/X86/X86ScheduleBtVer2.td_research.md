# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleBtVer2.td

Source group: `group-006633-e429ab9484ab`
Grouped report: `Docs/researches/groups/group-006633-e429ab9484ab_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleBtVer2.td`
Purpose: Scheduling model for AMD btver2/Jaguar. It describes a smaller, lower-issue machine than Zen/Piledriver, with explicit integer/AGU/FPU resources, PRF/RCU modeling, zero-idiom handling, and detailed atomic/RMW special cases.

Important symbols/configuration: `BtVer2Model` sets `IssueWidth = 2`, `MicroOpBufferSize = 64`, `LoadLatency = 5`, `MispredictPenalty = 14`, `PostRAScheduler = 1`, `CompleteModel = 0`. Resources are split across integer (`JALU0/1`, `JLAGU`, `JSAGU`, `JDiv`, `JMul`) and FP/SIMD (`JFPU0/1`, `JVALU0/1`, `JVIMUL`, `JSTC`, `JFPM`, `JFPA`). `JIntegerPRF`, `JFpuPRF`, and `JRCU` encode rename/retire structure. The helper multiclasses `JWriteResIntPair`, `JWriteResFpuPair`, and `JWriteResYMMPair` distinguish integer vs FP folded-load penalties and 256-bit cracking.

Dependencies/integration role: The file uses standard LLVM X86 sched classes (`Write*`, `InstRW`, `SchedWriteVariant`, `ReadAdvance`) and several scheduler predicates like `CheckLockPrefix`, `IsAtomicCompareAndSwap*`, and `ZeroIdiomVPERMPredicate`. Its integration role is broader than simple port mapping: it models output-operand latency separately from full instruction latency for atomic `XADD`/`XCHG`, which affects dependence tracking in generated schedules.

Risks: This model is quite manual. Atomic CAS/XADD/XCHG behavior is encoded with multiple custom `SchedWriteRes` fragments and predicate-driven variants; that is powerful but brittle. AVX/SSE4 support is incomplete in places, with many unsupported classes and many “+1 cycle latency” comments that suggest empirically tuned rather than systematically derived values. The register-file comments also highlight partial-register false-dependence behavior, which matters if later changes assume aggressive move elimination.

Study notes: Jaguar’s file is worth studying for its modeling techniques, not just its numbers. The most interesting parts are the explicit split between `JLAGU` and `JSAGU`, the special atomic compare-exchange variants, and the dependency-breaking/optimizable-move declarations at the end. Compared with Piledriver, Jaguar spends more code on special-case memory/atomic semantics and less on wide-vector throughput.

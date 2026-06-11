# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetMachine.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZTargetMachine.cpp`
- Purpose: owns SystemZ target-machine initialization, object-file selection, per-function subtarget creation, scheduler hooks, and the target-specific pass pipeline.
- Important symbols/config: `LLVMInitializeSystemZTarget()`, `createTLOF()`, `getEffectiveRelocModel()`, `getEffectiveSystemZCodeModel()`, `SystemZTargetMachine::{getSubtargetImpl,createMachineScheduler,createPostMachineScheduler}`, and `SystemZPassConfig`. Hidden CLI toggles `systemz-machine-combiner` and `generic-sched` alter pass/scheduler behavior.
- Dependencies/integration: ties together `SystemZSubtarget`, `SystemZMachineFunctionInfo`, `SystemZTargetObjectFile`, `SystemZTTIImpl`, target registration, and LLVM pass IDs such as `MachineCombinerID`, `IfConverterID`, `PostMachineSchedulerID`.
- Risks: duplicated `initializeSystemZShortenInstPass(PR)` call looks intentional or harmless but is worth checking; `SubtargetMap` keying is string-concatenation-based; function attributes mutate feature strings (`+soft-float`, `+backchain`) and rely on `resetTargetOptions(F)` side effects.
- Study notes: the pass order in `addPreEmitPass()` is the core backend policy; code-model comments explain why SystemZ defaults differ for JIT vs non-JIT and PIC vs non-PIC.

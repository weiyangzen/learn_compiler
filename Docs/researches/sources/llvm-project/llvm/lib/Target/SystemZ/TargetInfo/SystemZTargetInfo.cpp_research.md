# Research: sources/llvm-project/llvm/lib/Target/SystemZ/TargetInfo/SystemZTargetInfo.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/TargetInfo/SystemZTargetInfo.cpp`
- Purpose: registers the SystemZ target object with LLVM’s `TargetRegistry`.
- Important symbols/config: `getTheSystemZTarget()` singleton and `LLVMInitializeSystemZTargetInfo()` using `RegisterTarget<Triple::systemz, /*HasJIT=*/true>`.
- Dependencies/integration: consumed by higher-level target-machine/MC registration.
- Risks: `HasJIT=true` affects API-visible capability reporting.
- Study notes: this is the canonical entry point for SystemZ target discovery.

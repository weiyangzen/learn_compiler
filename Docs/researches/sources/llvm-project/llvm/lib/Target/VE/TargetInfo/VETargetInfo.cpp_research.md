# Research: sources/llvm-project/llvm/lib/Target/VE/TargetInfo/VETargetInfo.cpp

Source group: `group-006598-69e90d4573a8`
Grouped report: `Docs/researches/groups/group-006598-69e90d4573a8_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/TargetInfo/VETargetInfo.cpp`
- Purpose: registers the VE target with LLVM’s `TargetRegistry`.
- Important symbols/config: `getTheVETarget()` singleton and `LLVMInitializeVETargetInfo()` using `RegisterTarget<Triple::ve, /*HasJIT=*/false>`.
- Dependencies/integration: consumed by VE MC/codegen initialization.
- Risks: `HasJIT=false` is API-visible and constrains capability reporting.
- Study notes: canonical VE target discovery entry point.

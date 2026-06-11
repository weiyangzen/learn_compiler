# Research: sources/llvm-project/llvm/lib/Target/VE/VETargetMachine.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VETargetMachine.cpp`
- Purpose: registers the VE target, configures object-file lowering and pass pipeline, and creates per-function info/TTI.
- Important symbols/configuration: `LLVMInitializeVETarget` registers target machine plus asm-printer and DAG isel passes; default relocation model is `Static`; custom `VEELFTargetObjectFile` calls `InitializeELF`; `VEPassConfig` adds atomic expansion, VE DAG isel, and a late `LVLGen` pre-emit pass.
- Dependencies/integration: ties together `VEMachineFunctionInfo`, `VETargetTransformInfo`, subtarget, pass registry, and ELF object lowering.
- Risks/study notes: `isMachineVerifierClean()` is false in the header, so pipeline/debugging may tolerate known verifier issues; `LVLGen` placement after scheduling/RA is explicitly required.

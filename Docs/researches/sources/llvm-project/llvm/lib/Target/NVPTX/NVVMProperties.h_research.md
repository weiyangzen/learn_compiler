# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVVMProperties.h

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVVMProperties.h`
- Purpose: declaration surface for NVVM property queries used across the NVPTX backend.
- Important symbols: `isKernelFunction`, `PTXOpaqueType`, launch-dimension accessors (`getMaxNTID`, `getReqNTID`, `getClusterDim`, `getOverall*`), resource queries (`getPTXOpaqueType`, `isManaged`), and ABI helpers (`isParamGridConstant`, `getAlign`).
- Integration: lightweight header wrapping LLVM IR types; callers can ask for NVVM semantics without depending on metadata parsing details.
- Risks: the inline `getAlign(const Function&, unsigned)` only checks stack-alignment attributes; callers needing legacy metadata must use the `CallInst` overload.
- Study notes: `isKernelFunction` is purely calling-convention based, so any earlier pass that fails to set `PTX_Kernel` will disable all downstream kernel-only logic here.

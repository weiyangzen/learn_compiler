# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/PALMetadata.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/PALMetadata.cpp`
- Purpose: tests `AMDGPUPALMetadata` handling of PAL pipeline YAML and deferred `MCExpr` resource-register values.
- Important symbols/config: fixture builds `GCNTargetMachine`, module, subtarget, machine function, and metadata object; tests call `setFromString`, `setRsrc2`, `resolvedAllMCExpr`, and `toString`.
- Dependencies/integration: depends on PAL metadata YAML schema, `MCContext` symbols/expressions, and calling-convention keyed resource register fields.
- Risks/study notes: behavior is OR-accumulation across preset, constant, and symbolic values; unresolved symbols intentionally suppress “fully resolved” state until symbol values are provided.

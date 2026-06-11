# Research: sources/llvm-project/llvm/lib/TargetParser/AMDGPUTargetParser.cpp

Source group: `group-006639-bd99137d588a`
Grouped report: `Docs/researches/groups/group-006639-bd99137d588a_research.md`

## `sources/llvm-project/llvm/lib/TargetParser/AMDGPUTargetParser.cpp`
- Maps AMDGPU CPU strings to enum kinds, ISA versions, canonical names, and a dense default feature map for many AMDGCN generations, including SPIR-V special handling and wavefront-size validation.
- Integration role is target-feature normalization before backend subtarget construction; the main study point is `fillAMDGCNFeatureMap`’s large switch with intentional fallthrough, where correctness depends on cumulative feature inheritance and on `insertWaveSizeFeature` rejecting contradictory or unsupported wave32/wave64 requests.

# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/AMDGPUUnitTests.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/AMDGPUUnitTests.cpp`
- Purpose: shared AMDGPU unittest support plus substantive tests for occupancy/register-limit math, dynamic VGPR constraints, subregister reverse composition, and named operand lookup.
- Important symbols/config: `initializeAMDGPUTarget`, `createAMDGPUTargetMachine`, `checkMinMax`, `testGPRLimits`, `testDynamicVGPRLimits`, and `testAbsoluteLimits`; optional `cl::opt<bool> PrintCpuRegLimits` exposes diagnostic tables.
- Dependencies/integration: instantiates many `GCNSubtarget` variants across arch list and wavefront modes, queries occupancy/VGPR limits, builds synthetic IR functions for waves-per-EU attribute checks, and uses generated AMDGPU operand-name helpers.
- Risks/study notes: heavy table/property-style validation rather than single examples; especially useful for understanding the contract between occupancy calculations, `amdgpu-dynamic-vgpr-block-size`, and subregister composition APIs.

# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/CMakeLists.txt

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/CMakeLists.txt`
- Purpose: defines the AMDGPU unittest target and required backend/frontend components.
- Important symbols/config: include dirs cover AMDGPU backend and generic unittest CodeGen helpers; link components include codegen, desc/info/utils, MIR parser, GlobalISel, and pass infrastructure.
- Dependencies/integration: `add_llvm_target_unittest(AMDGPUTests ...)` bundles AMDGPU-specific tests into one binary.
- Risks/study notes: absence of `SelectionDAG` from link components matches these tests’ focus on MIR/GlobalISel/subtarget infrastructure rather than DAG lowering.

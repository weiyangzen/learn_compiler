# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/LiveRegUnits.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/LiveRegUnits.cpp`
- Purpose: validates `LiveRegUnits` backward stepping around block VGPR save/restore pseudos.
- Important symbols/config: MIR models a save of a wide VGPR block, a clobbering `S_NOP`, and restore; test checks availability patterns for interleaved callee-saved and caller-saved VGPR ranges after successive backward steps.
- Dependencies/integration: uses `AMDGPUCodeGenTestBase`, `GCNSubtarget`, MIR parsing, and `LiveRegUnits`/register info.
- Risks/study notes: comments note a known conservative/unfortunate behavior before the save, where the whole saved block becomes unavailable regardless of CSR status; useful when diagnosing scavenging or allocation around block-save pseudos.

# Research: sources/llvm-project/llvm/unittests/Target/AMDGPU/UniformityAnalysisTest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AMDGPU/UniformityAnalysisTest.cpp`
- Purpose: ensures `UniformityInfo` conservatively treats IR values created after the analysis run as divergent.
- Important symbols/config: helper `computeUniformity` builds `DominatorTree`, `CycleInfo`, and `UniformityInfo`; test parses an AMDGPU kernel with uniform `inreg` args, then inserts a post-analysis `mul` via `IRBuilder`.
- Dependencies/integration: uses `TargetTransformInfo` from an AMDGPU target machine and generic uniformity analysis.
- Risks/study notes: this documents a cache/invalidation boundary: `UniformValues` are not updated for newly created IR, so callers must not assume post-analysis instructions inherit prior uniformity facts.

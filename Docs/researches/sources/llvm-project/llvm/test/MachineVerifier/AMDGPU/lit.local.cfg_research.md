# Research: sources/llvm-project/llvm/test/MachineVerifier/AMDGPU/lit.local.cfg

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MachineVerifier/AMDGPU/lit.local.cfg`
This config skips AMDGPU MachineVerifier tests unless the `AMDGPU` target is built. It is test-harness plumbing only. Its integration role is to make target-specific verifier suites conditional on backend availability.

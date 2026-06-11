# Research: sources/llvm-project/llvm/test/MachineVerifier/convergencectrl/AMDGPU/lit.local.cfg

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MachineVerifier/convergencectrl/AMDGPU/lit.local.cfg`
This is another AMDGPU target-availability gate, specifically for the convergence-control verifier subdirectory. Integration role is identical to the other `lit.local.cfg` files. It keeps feature-specific verifier tests from running on builds without the backend.

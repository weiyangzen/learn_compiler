# Research: sources/llvm-project/llvm/test/MC/ELF/AMDGPU/lit.local.cfg

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/AMDGPU/lit.local.cfg`
Purpose: overrides the parent gating so AMDGPU ELF tests depend on `AMDGPU`, not `X86`. The only logic is resetting `config.unsupported`.

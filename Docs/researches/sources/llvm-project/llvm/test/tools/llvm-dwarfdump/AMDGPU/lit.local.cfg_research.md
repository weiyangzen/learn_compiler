# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AMDGPU/lit.local.cfg

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AMDGPU/lit.local.cfg`
- Purpose/role: AMDGPU target gate for these tests.
- Key content: Sets `config.unsupported = True` unless `"AMDGPU"` is in `config.root.targets`.
- Risks/study notes: Standard lit gating.

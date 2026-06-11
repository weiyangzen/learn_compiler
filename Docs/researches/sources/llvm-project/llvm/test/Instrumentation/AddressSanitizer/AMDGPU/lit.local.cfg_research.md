# Research: sources/llvm-project/llvm/test/Instrumentation/AddressSanitizer/AMDGPU/lit.local.cfg

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/AddressSanitizer/AMDGPU/lit.local.cfg`
Purpose: gates AddressSanitizer AMDGPU tests. Configuration disables the directory unless `"AMDGPU"` is in `config.root.targets`. Dependencies/integration: lit target filtering. Risks/study notes: none beyond suite visibility.

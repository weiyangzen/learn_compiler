# Research: sources/llvm-project/llvm/test/Object/AMDGPU/lit.local.cfg

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/AMDGPU/lit.local.cfg`
Purpose: target gate for the AMDGPU object tests. The only configuration is `config.unsupported = True` unless `"AMDGPU"` appears in `config.root.targets`; integration is with lit test discovery. Risk/study note: misconfigured target lists silently skip the whole directory.

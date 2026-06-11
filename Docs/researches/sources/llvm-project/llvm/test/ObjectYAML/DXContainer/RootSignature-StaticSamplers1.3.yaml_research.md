# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplers1.3.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplers1.3.yaml`
Purpose: same static-sampler path as above, but for root signature `Version: 3` with the extra `SAMPLER_FLAG_UINT_BORDER_COLOR` bit. Dependencies are the DXContainer root-signature schema and version-gated field handling in `yaml2obj`/`obj2yaml`; integration role is to prove v1.3-only sampler flags survive round-trip without changing legacy fields. Risk: version-specific flag packing is easy to regress because the structure size also changes from `76` to `80`.

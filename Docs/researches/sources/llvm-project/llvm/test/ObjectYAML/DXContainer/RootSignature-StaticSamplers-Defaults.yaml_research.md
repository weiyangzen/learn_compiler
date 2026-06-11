# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplers-Defaults.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplers-Defaults.yaml`
Purpose: round-trip a DXContainer `RTS0` root signature where the static sampler omits most fields so `obj2yaml` must materialize defaults. Important fields are `Version: 2`, zero root parameters, one sampler at offset `24`, and only register/space/visibility are explicit; the check proves default filter/addressing/LOD/border/anisotropy values and root flags are ABI-stable. Risk/study note: defaults are versioned behavior, so any change in sampler default tables or float formatting breaks this test immediately.

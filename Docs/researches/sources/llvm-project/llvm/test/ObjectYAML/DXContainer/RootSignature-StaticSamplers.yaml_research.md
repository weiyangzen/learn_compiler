# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplers.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplers.yaml`
Purpose: positive coverage for explicitly populated static sampler fields in a DXContainer root signature. Important symbols/configuration are sampler enums (`MinLinearMagMipPoint`, `Mirror`, `MirrorOnce`, `TransparentBlack`, `Mesh`) plus non-integer floats that are normalized on output (`8.90` becomes `8.9`); integration is `yaml2obj` encoding plus `obj2yaml` enum/value decoding. Risk/study note: this is mainly guarding enum-string mappings and float canonicalization.

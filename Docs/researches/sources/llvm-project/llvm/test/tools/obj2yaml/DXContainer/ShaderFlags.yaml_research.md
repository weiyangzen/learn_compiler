# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderFlags.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderFlags.yaml`
Purpose: exercises full `SFI0` shader-feature flag decoding with a dense mix of true/false bits. Important symbols are the many named flag fields under `Flags`; integration role is proving obj2yaml emits the structured bitfield instead of opaque bytes, with risk around bit-position mapping and omission policy.

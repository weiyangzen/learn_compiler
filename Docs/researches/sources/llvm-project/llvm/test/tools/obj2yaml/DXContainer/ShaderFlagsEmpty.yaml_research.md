# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderFlagsEmpty.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ShaderFlagsEmpty.yaml`
Purpose: confirms obj2yaml omits the `Flags` block entirely when all shader feature bits are false. This is a default-elision regression test; risk is noisy YAML or semantic mismatch between empty flags and absent flags.

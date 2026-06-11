# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/shlink.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/shlink.yaml`
Purpose: verifies obj2yaml reports unresolved `sh_link` errors for regular sections and resolves valid numeric or named links correctly. Important field is `Link`; risk is silent loss of broken references, which the first test explicitly guards against.

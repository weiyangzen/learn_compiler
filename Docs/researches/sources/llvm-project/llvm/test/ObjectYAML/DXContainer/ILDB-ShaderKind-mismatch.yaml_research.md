# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/ILDB-ShaderKind-mismatch.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/ILDB-ShaderKind-mismatch.yaml`
Purpose: negative DXContainer test ensuring `ILDB` and `DXIL` program headers agree on shader kind. Important fields are `DXIL.Program.ShaderKind: 4` versus `ILDB.Program.ShaderKind: 5`, and the expected failure message comes from `obj2yaml`. Study note: this is schema consistency validation across container parts, not binary parsing of payloads.

# Research: sources/llvm-project/llvm/test/tools/obj2yaml/COFF/long-section-name.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/long-section-name.yaml`
Purpose: validates long COFF section-name round-tripping through the string table. The key configuration is a section named `.long_section_name` under an I386 header; the main risk is obj2yaml emitting a shortened/raw representation instead of the symbolic long name.

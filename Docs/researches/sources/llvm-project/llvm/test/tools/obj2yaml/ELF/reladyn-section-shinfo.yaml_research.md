# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/reladyn-section-shinfo.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/reladyn-section-shinfo.yaml`
Purpose: documents that dynamic relocation section `.rela.dyn` normally keeps `sh_info == 0` without needing explicit YAML, while obj2yaml still preserves flags/link metadata. Integration role is a focused regression against past incorrect `Info` emission.

# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/sh-addralign.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/sh-addralign.yaml`
- Purpose: confirms `AddressAlign` affects both `sh_addralign` and actual file offset alignment.
- Integration role: this is a simple physical-layout regression ensuring placement honors alignment, not just header metadata.

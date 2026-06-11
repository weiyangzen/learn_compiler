# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-address-assign.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-address-assign.yaml`
- Purpose: documents automatic `sh_addr` assignment for allocatable sections in `ET_EXEC`/`ET_DYN`, including gaps from `Fill` and effects of explicit addresses and alignment.
- Important rules: `ET_REL` does not auto-assign addresses unless explicitly requested, `ShSize` does not influence VA assignment, and implicit `.dynsym`/`.dynstr` creation participates in the address space.

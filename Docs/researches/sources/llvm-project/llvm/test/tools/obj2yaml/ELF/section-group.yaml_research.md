# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/section-group.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/section-group.yaml`
Purpose: checks `SHT_GROUP` dumping with symbolic members, signature-symbol resolution through `sh_info`, omission of default `EntSize`, and failure modes for bad entry size or invalid signature symbol index. Important fields are `Members` with `GRP_COMDAT` and section references; risk is confusion between section indices and special group flag words.

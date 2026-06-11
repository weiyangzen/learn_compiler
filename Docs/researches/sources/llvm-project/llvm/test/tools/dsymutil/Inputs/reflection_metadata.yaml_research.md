# Research: sources/llvm-project/llvm/test/tools/dsymutil/Inputs/reflection_metadata.yaml

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/dsymutil/Inputs/reflection_metadata.yaml`
Large reduced `obj2yaml` dump of a Mach-O object containing Swift reflection sections such as `__swift5_typeref`, `__swift5_fieldmd`, `__swift5_assocty`, and a dense string table of Swift metadata symbols. It is a dsymutil fixture for preserving reflection metadata and relocations; study section names, relocation forms, and linker-option load commands rather than the raw hex payload.

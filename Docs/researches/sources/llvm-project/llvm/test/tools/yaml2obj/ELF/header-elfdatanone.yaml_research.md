# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/header-elfdatanone.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/header-elfdatanone.yaml`
- Purpose: demonstrates yaml2obj can deliberately emit an invalid ELF identification value `ELFDATANONE`.
- Integration role: this is raw-binary tooling coverage for malformed-but-emittable headers, checked via `od` rather than structural readers.

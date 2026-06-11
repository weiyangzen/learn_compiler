# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-section.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-section.yaml`
- Purpose: checks default `sh_entsize` for `SHT_DYNAMIC` is class-dependent (`16` for ELF64, `8` for ELF32).
- Study note: also confirms `EntSize` can be overridden arbitrarily, so default ABI sizing and raw header override paths are both covered.

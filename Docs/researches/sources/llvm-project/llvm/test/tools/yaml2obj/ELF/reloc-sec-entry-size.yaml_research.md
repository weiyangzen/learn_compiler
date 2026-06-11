# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec-entry-size.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec-entry-size.yaml`
- Purpose: checks default `sh_entsize` for relocation section kinds (`RELA`, `REL`, `RELR`) by class, and explicit overrides including `CREL`.
- Integration role: this is pure section-header ABI coverage for relocation tables.

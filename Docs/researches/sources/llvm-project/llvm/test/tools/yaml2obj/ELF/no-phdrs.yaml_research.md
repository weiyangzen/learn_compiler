# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/no-phdrs.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/no-phdrs.yaml`
- Purpose: confirms ELF headers zero `e_phoff` and `e_phentsize` when no `ProgramHeaders` are present.
- Study note: a small but ABI-relevant default-header regression guard.

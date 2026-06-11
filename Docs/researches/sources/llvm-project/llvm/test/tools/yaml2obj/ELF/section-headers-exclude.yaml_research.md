# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-headers-exclude.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-headers-exclude.yaml`
- Purpose: covers `SectionHeaderTable.Excluded`, which removes chosen sections from the section header table and from `.shstrtab`.
- Risks/integration: excluded sections cannot be explicit link/info/member/symbol targets, implicit links to excluded `.strtab`/`.symtab`/`.dynsym`-style sections fall back to `0`, exclude-all is supported, `.shstrtab` exclusion forces `e_shstrndx=0`, and `Excluded` is incompatible with `NoHeaders`.

# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-shlink.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-shlink.yaml`
Purpose: verifies how `.symtab.sh_link` is chosen or overridden: explicit numeric `0`, default link to `.strtab`, explicit link to another section by index, or link by section name. Dependency is `llvm-readobj -S`; study note: YAML can override the conventional `.symtab`→`.strtab` relationship.

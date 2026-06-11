# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/shstrtab.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/shstrtab.yaml`
Purpose: exhaustive regression for ELF `SectionHeaderStringTable` selection in `yaml2obj`, covering custom names, reuse of `.strtab`/`.dynstr`, explicit `.shstrtab`, explicit section-header-table ordering/exclusion, uniquified names, and override of implicit string-table bytes via `Type`/`EntSize`/`Size`/`Content`. Dependencies/integration: `yaml2obj` output is validated with `llvm-readelf`, `cmp`, and `FileCheck`; key risks/study points are that SHSTRTAB choice changes implicit section synthesis and flags, excluded SHSTRTAB can force `e_shstrndx` to `0`, and several invalid cases are intentionally diagnosed when the target section is also needed for symbols or DWARF strings.

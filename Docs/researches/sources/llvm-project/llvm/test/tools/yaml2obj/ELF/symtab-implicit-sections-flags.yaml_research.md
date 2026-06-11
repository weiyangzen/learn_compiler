# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-implicit-sections-flags.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-implicit-sections-flags.yaml`
Purpose: tests default and user-specified `Flags` for implicit `.symtab` and `.dynsym`, including the default `SHF_ALLOC` only on `.dynsym`. Dependency is `llvm-readobj -S`; study note: implicit symbol-table sections behave like string-table tests above, but with different defaults.

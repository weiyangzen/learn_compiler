# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/symtab.yaml

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/symtab.yaml`
Purpose: validate full Mach-O symbol table and string table round-trip. Important symbols are `LinkEditData.NameList` records (`n_strx`, `n_type`, `n_sect`, `n_desc`, `n_value`) and `StringTable` entries with mangled C++ names and dyld symbols. Risk: string-index drift, nlist field normalization, and section-number coupling.

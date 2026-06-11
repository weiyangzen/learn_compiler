# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/implicit-sections-order.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/implicit-sections-order.yaml`
Purpose: validates when allocatable implicit sections like `.dynsym`, `.dynstr`, `.symtab`, `.strtab`, and `.shstrtab` must be emitted explicitly, and preserves their interleaving among ordinary sections. Important dependencies are `llvm-readelf` plus `obj2yaml`; risk is wrong omission of allocatable implicit sections or broken `Link` relations when only some implicit tables are materialized.

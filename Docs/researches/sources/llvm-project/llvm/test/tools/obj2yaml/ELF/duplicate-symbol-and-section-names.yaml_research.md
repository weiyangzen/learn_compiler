# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/duplicate-symbol-and-section-names.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/duplicate-symbol-and-section-names.yaml`
Purpose: verifies obj2yaml uniquifies duplicate section and symbol names using ` (n)` suffixes, preserves relocation references to duplicate symbols, and avoids needless renaming when `.symtab` and `.dynsym` share the same symbol identity. This is an integration test for name canonicalization across sections, symbols, and relocations; risk is ambiguous references or unstable suffix numbering.

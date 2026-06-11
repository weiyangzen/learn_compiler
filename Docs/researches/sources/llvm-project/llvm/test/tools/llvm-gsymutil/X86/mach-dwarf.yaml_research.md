# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/mach-dwarf.yaml

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/mach-dwarf.yaml`
Purpose: end-to-end `llvm-gsymutil` regression for converting a Mach-O-with-DWARF fixture into GSYM, then validating address lookup, verbose lookup, and full dump output via `FileCheck`. Important data includes a skinny x86_64 Mach-O, `LC_UUID`, `LC_SYMTAB`, `__TEXT/__DWARF/__LINKEDIT` segments, two real functions (`_Z3fooi`, `main`), and DWARF line/inlining metadata that should survive conversion. Dependencies are `yaml2obj`, Mach-O/YAML schema support, DWARF parsing, GSYM emission, and deterministic pretty-printing. Integration role: this fixture ties symbol table ingestion, DWARF line tables, inline call reconstruction, base-address handling, and GSYM header/address-table layout together. Risks/study notes: the test is intentionally brittle to formatting and exact UUID/address encodings; it is a strong reference for what `llvm-gsymutil` considers canonical inline lookup behavior on Mach-O.

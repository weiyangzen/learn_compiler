# Research: sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-mangled-name-replacement.yaml

Source group: `group-007002-7091222c7ebe`
Grouped report: `Docs/researches/groups/group-007002-7091222c7ebe_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-gsymutil/X86/elf-mangled-name-replacement.yaml`
Purpose: verifies same-range deduplication prefers the full symbol-table Itanium-mangled name over a shortened DWARF function name while preserving the DWARF line table. Important data is a single DWARF subprogram named `make_ftype` spanning the exact same range as ELF symbol `_Z10make_ftypePci`, plus two line entries in `main.cpp`. Dependencies are `yaml2obj`, `llvm-gsymutil`, and `FileCheck`; integration role is the dedup/name-replacement policy when DWARF and symtab describe the same code range. Risk/study note: the test is narrowly about name substitution without losing source locations.

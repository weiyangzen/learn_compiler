# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-reloc-directive.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-reloc-directive.s`
Purpose: basic `.reloc` directive round-trip and object relocation emission test for PPC64, including both ELF names and BFD aliases. Important expressions include relocations against `.data`, `foo+4`, constants, and types like `R_PPC64_ADDR32`, `R_PPC64_REL16_HI`, `BFD_RELOC_16`, etc. Integration role: validates parser/pretty-printer/object writer consistency for manual relocation directives. Risk/study note: it distinguishes symbol-plus-addend relocations from pure absolute addends, so changes in relocation printing can break it.

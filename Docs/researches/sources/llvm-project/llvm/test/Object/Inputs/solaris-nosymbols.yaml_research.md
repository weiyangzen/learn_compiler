# Research: sources/llvm-project/llvm/test/Object/Inputs/solaris-nosymbols.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/solaris-nosymbols.yaml`
Purpose: tiny ELF64 relocatable input with no symbol table. Important configuration is only `EM_X86_64`, `ET_REL`, little-endian ELF64. Study note: this fixture exists to ensure consumers tolerate symbol-less ELF files.

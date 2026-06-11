# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_reloc_addsub.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_reloc_addsub.s`
Purpose: exercises LoongArch additive/subtractive relocation composition, including `R_LARCH_ADD6/SUB6` and ULEB128 encodings. `named_data` and `leb_data` store differences between `.L0` and `.L1` in multiple widths; integration checks final encoded values after relocation math. Risk: especially useful for non-instruction relocations and relocations into variable-length encodings.

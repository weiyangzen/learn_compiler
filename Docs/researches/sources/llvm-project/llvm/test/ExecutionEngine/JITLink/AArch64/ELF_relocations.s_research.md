# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_relocations.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_relocations.s`
Purpose: comprehensive AArch64 ELF relocation suite. It covers local branches, ADR/ADRP/ADD forms, GOT and stub generation for externals, load/store low-12 relocations, MOVZ/MOVK absolute chunks, ABS64 pointers, and conditional/test branches using `named_data`, `named_func`, `external_data`, and `external_func`. Risk/study note: this file is effectively a relocation catalog and is valuable for mapping JITLink edge kinds to ISA encodings.

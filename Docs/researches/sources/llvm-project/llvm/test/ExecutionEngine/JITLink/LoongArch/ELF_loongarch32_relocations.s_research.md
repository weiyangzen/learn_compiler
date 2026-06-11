# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch32_relocations.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/LoongArch/ELF_loongarch32_relocations.s`
Purpose: comprehensive LoongArch32 relocation suite. It covers B26, PCADD/PCALA HI20+LO12 pairs, external-call stubs and GOT entries, GOT PCADD/PC pairs, CALL30, and B16/B21 branches using `named_data`, `local_func`, and synthetic externals. Study note: this is the primary map from LoongArch ELF relocation names to expected immediate semantics in JITLink.

# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs2.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs2.s`
- Purpose/integration: second packed-relocation fixture, this time using 32-bit-style relocation infos and a large grouped-by-info block.
- Key/risk/study: the first group mixes `R_386_32` and `R_386_GOT32`, while the second uses shared info `R_386_RELATIVE` with repeated negative offset deltas; this is good for studying stateful reuse rules in APS2 streams.

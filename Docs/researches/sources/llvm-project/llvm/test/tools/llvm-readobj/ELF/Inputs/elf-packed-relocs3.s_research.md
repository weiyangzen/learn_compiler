# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs3.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/Inputs/elf-packed-relocs3.s`
- Purpose/integration: third APS2 fixture focused on alternating addend-bearing and addend-free groups.
- Key/risk/study: the stream explicitly encodes relative relocations with addend deltas, then x86_64 relocations without addends, then with addends again; this isolates `RELOCATION_GROUP_HAS_ADDEND_FLAG` behavior.

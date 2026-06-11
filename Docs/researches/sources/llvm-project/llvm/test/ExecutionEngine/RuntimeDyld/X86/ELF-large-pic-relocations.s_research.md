# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF-large-pic-relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF-large-pic-relocations.s`
Purpose: x86-64 large-model PIC RuntimeDyld test. `lea_*` functions compute addresses of static/global/external arrays using `_GLOBAL_OFFSET_TABLE_`, `@GOTOFF`, and `@GOT`; checks assert GOT-base deltas, GOTOFF values, and GOT slot index 0 for `extern_data`. Integration role: large-model PIC relocation support. Study note: comments derive the source C intent, which helps map the sequences.

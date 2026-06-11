# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_PIC_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/ELF_ARM64_PIC_relocations.s`
Purpose: PIC/GOT relocation test for RuntimeDyld on ELF/AArch64. It materializes GOT pages for externals `f`, `g`, and local `_s` using `adrp`/`ldr`, then checks both GOT contents and encoded page/slot offsets under explicit `.got` placement. Integration role: validates AArch64 GOT-page and GOT-lo12 relocation handling. Study note: mapping `.got` to a page boundary makes the page-delta math easy to assert.

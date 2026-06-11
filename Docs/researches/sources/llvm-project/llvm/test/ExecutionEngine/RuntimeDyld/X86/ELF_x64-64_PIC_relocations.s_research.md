# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x64-64_PIC_relocations.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x64-64_PIC_relocations.s`
Purpose: PIC relocation test for GOT-based access to an external global. The key symbol is `foo`, whose `movq G@GOTPCREL(%rip), %rax` plus dereference exercises ELF x86_64 GOTPCREL relocation against external `G` produced from `Inputs/ExternalGlobal.ll`; the second RUN maps two copies more than 2GB apart to stress large address separation. Dependencies/integration: `llvm-mc`, `llc`, and `llvm-rtdyld`; it validates RuntimeDyld’s PIC and GOT behavior, not program semantics. Risks/study notes: the embedded LLVM IR comment says `ret i32 %ret` although the source file returns through `%eax` after loading a pointer-sized address; treat the assembly as authoritative.

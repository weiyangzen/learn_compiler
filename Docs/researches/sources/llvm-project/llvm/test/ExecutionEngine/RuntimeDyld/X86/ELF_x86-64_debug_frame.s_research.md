# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86-64_debug_frame.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF_x86-64_debug_frame.s`
Purpose: tests RuntimeDyld treatment of `.debug_frame` rather than executable text. Symbol `foo` is wrapped in CFI directives, `.cfi_sections .debug_frame` forces emission there, and checks assert section address zero plus relocated FDE CIE offset zero. Dependencies/integration: `llvm-mc` and `llvm-rtdyld` on Linux ELF. Risks/study notes: this is about debug-section relocation policy, not unwinding at runtime.

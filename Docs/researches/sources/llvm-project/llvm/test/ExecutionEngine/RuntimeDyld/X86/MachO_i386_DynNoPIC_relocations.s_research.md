# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_i386_DynNoPIC_relocations.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_i386_DynNoPIC_relocations.s`
Purpose: broad i386 Mach-O relocation test covering section-difference, vanilla, scattered, stubs, non-lazy pointers, and common/zerofill symbols. Important symbols are `bar`, `tmp0$pb`, `inst1`/`inst2`/`inst3`, `bling$stub`, `x$non_lazy_ptr`, `x`, `bling`, and `y`; the initial `.long 4` intentionally moves the tested section off zero. Dependencies/integration: `llvm-mc` and `llvm-rtdyld -check` on `i386-apple-macosx10.4`. Risks/study notes: dense Mach-O-specific syntax makes it a good reference for relocation forms, but it validates encoded addends rather than functional execution.

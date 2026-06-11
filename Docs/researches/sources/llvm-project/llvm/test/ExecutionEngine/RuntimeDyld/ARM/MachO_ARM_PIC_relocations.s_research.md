# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/MachO_ARM_PIC_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/ARM/MachO_ARM_PIC_relocations.s`
Purpose: Mach-O ARM PIC relocation suite. It checks section-difference relocations in `movw/movt`, stub generation for external/common symbol `baz` and internal symbol `bar`, ordinary absolute data relocation `bar + 4`, and non-lazy symbol pointer fixup `foo$non_lazy_ptr`. Integration role: ARM Mach-O PIC and stub semantics. Study note: `reverse_iteration` is required, hinting at ordering sensitivity in relocation processing.

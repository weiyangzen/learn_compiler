# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_i386_eh_frame.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_i386_eh_frame.s`
Purpose: verifies `__eh_frame` relocation for i386 Mach-O CFI. Important symbols are `bar`, `main`, and the `.cfi_*` labels; checks assert that the FDE PC-begin field resolves to `main` and that the range length is `0x9` after mapping `__text` to `0x2000`. Dependencies/integration: `llvm-mc` and `llvm-rtdyld` with `-map-section`. Risks/study notes: focused on unwind metadata correctness, not call behavior.

# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_empty_ehframe.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/MachO_empty_ehframe.s`
Purpose: verifies RuntimeDyld does not fail on an empty Mach-O `__eh_frame` section. Configuration is just `.section __TEXT,__eh_frame` and `.macosx_version_min`. Dependencies/integration: `llvm-mc` builds Mach-O, `llvm-rtdyld -verify` loads it. Risks/study notes: pure crash-resistance coverage; no content relocation is exercised.

# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/MachO_ARM64_relocations.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/AArch64/MachO_ARM64_relocations.s`
Purpose: Mach-O/AArch64 RuntimeDyld relocation suite. It checks branch26, page/pageoff pairs, GOT-load page/pageoff pairs, explicit addends, unsigned pointer relocations, subtractor, and pointer-to-GOT 32-relative / 64-absolute forms. Dependencies include mapped text address and dummy external `_dummy1`. Integration role: broad Mach-O ARM64 relocation correctness. Risk: multiple relocation families packed into one file make failures harder to localize.

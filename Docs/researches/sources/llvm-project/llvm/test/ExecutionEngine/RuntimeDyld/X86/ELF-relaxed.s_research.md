# Research: sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF-relaxed.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/RuntimeDyld/X86/ELF-relaxed.s`
Purpose: regression test that RTDyldELF does not crash on a relaxed relocation case involving `foo.c@GOTPCREL`. The file intentionally says “unimplemented relocation” used to crash. Integration role: robustness in presence of relaxed/odd ELF symbol references. Risk: success-only.

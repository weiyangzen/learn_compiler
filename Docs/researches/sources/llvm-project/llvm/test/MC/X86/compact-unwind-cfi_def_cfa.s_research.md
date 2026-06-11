# Research: sources/llvm-project/llvm/test/MC/X86/compact-unwind-cfi_def_cfa.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/compact-unwind-cfi_def_cfa.s`
Purpose: regression that compact-unwind generation does not crash when `.cfi_def_cfa`/`.cfi_def_cfa_register` patterns appear in hand-written assembly. Important symbols/config: `SaveRegisters`/`RestoreRegisters` macros, many pushes/movdqa saves, and final `.cfi_def_cfa rsp, 8` / `.cfi_same_value rbp`. Integration role: mostly tests assembler/Mach-O unwind metadata plumbing and `__eh_frame` emission; risk/study note: comments explicitly say actual frame semantics are checked elsewhere.

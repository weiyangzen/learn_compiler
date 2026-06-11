# Research: sources/llvm-project/llvm/test/MC/X86/index-operations.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/index-operations.s`
Purpose: exhaustive cross-mode validation for implicit-index string/IO instructions and a few newer indexed-memory instructions. Important symbols/config: `lods/stos/scas/cmps/movs/outs/ins`, plus `movdir64b`, `enqcmd`, and `enqcmds`, run in x86-64, i386, and code16 modes with many valid/invalid base-register forms. Integration role: stresses address-size defaults, implicit register selection, and detailed diagnostics for base/index legality; risk/study note: this is one of the best study files for how MC models implicit-address instructions across modes.

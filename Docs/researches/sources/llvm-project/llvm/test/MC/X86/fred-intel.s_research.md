# Research: sources/llvm-project/llvm/test/MC/X86/fred-intel.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/fred-intel.s`
Purpose: Intel-syntax mirror for FRED `erets`/`eretu`. Important symbols/config: `-x86-asm-syntax=intel -output-asm-variant=1` and exact opcode bytes. Integration role: ensures syntax front-end differences do not affect these zero-operand instructions; risk/study note: complements the AT&T file, but without the negative i386 coverage.

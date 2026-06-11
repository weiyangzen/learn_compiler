# Research: sources/llvm-project/llvm/test/MC/X86/displacement-overflow.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/displacement-overflow.s`
Purpose: check hard errors for out-of-range RIP-relative displacements and warnings for truncation/shortening in 32-bit and 16-bit modes. Important symbols/config: large positive/negative displacements, `{disp8}` decorators, and optional `.code16` block under `A16`. Integration role: tests expression evaluation and operand-range validation in the encoder; risk/study note: the distinction between fatal x64 RIP overflow and warning-based signed shortening is the main rule to retain.

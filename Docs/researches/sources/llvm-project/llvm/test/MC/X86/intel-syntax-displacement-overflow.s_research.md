# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-displacement-overflow.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-displacement-overflow.s`
Purpose: Intel-syntax mirror of displacement overflow/truncation tests. Important symbols/config: RIP-relative out-of-range errors, 32-bit shortening warnings, `{disp8}` decorators, and optional `.code16` cases. Integration role: confirms Intel expression parsing feeds the same range-checking logic as AT&T syntax; risk/study note: mostly useful when debugging syntax-front-end parity.

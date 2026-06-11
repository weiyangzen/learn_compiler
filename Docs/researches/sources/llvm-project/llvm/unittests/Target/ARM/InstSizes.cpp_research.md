# Research: sources/llvm-project/llvm/unittests/Target/ARM/InstSizes.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/ARM/InstSizes.cpp`
- Purpose: validates ARM/Thumb `getInstSizeInBytes` for many pseudos and special instructions.
- Important symbols/config: `runChecks` builds synthetic MIR with constants and inline jump table; tests cover materialization pseudos, speculation barriers, SJLJ setjmp/longjmp variants, constpool/jumptable pseudos, `SPACE`, and inline asm sizing.
- Dependencies/integration: uses `ARMSubtarget`, `ARMBaseInstrInfo`, MIR parser, and Thumbv8.1-M target setup.
- Risks/study notes: sizes often reflect lowered sequences rather than a single encoding; inline asm tests show size accounting integrates assembler-estimated bytes, including branch-target operands.

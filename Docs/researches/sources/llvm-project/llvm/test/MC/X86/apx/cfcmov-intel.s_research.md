# Research: sources/llvm-project/llvm/test/MC/X86/apx/cfcmov-intel.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cfcmov-intel.s`
- Purpose: Intel-syntax companion to the AT&T `cfcmov` coverage, validating the same APX encodings and condition-code matrix under `-x86-asm-syntax=intel -output-asm-variant=1`.
- Important details: It checks Intel operand ordering, explicit `word/dword/qword ptr` memory typing, and canonical printed mnemonics like `cfcmovb`, `cfcmovbe`, etc. Integration role is parser/printer parity across syntax modes; study note is that this file is best compared line-for-line with the AT&T version to isolate syntax-only differences from encoding behavior.

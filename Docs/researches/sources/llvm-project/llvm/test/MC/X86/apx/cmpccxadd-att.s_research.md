# Research: sources/llvm-project/llvm/test/MC/X86/apx/cmpccxadd-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cmpccxadd-att.s`
- Purpose: Exercises APX `cmpccxadd` family encodings in AT&T syntax for many condition codes (`cmpaxadd`, `cmpbexadd`, `cmpbxadd`, etc.) over dword/qword memory destinations.
- Important details: The file mixes `{evex}` legacy-register cases with native APX `%r18+` cases and checks `i386` rejection. Integration-wise this stresses 4-operand-style EVEX/APX instruction definitions with condition-dependent opcodes; risk is misbinding the opcode byte to the wrong condition alias or mishandling memory-only destination forms.

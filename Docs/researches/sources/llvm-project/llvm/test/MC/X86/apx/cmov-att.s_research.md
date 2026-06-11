# Research: sources/llvm-project/llvm/test/MC/X86/apx/cmov-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cmov-att.s`
- Purpose: Tests APX EVEX `cmov*` encodings in AT&T syntax, including all major condition codes, register/memory source variants, and 3-operand forms that write a distinct destination register.
- Important details: Dual RUN lines also assert `i386` rejection, with `# ERROR-COUNT-96` guarding that these forms stay x86_64-only. This is core assembler validation for APX generalized CMOV semantics; study note is the EVEX P2 byte differentiates condition code, while memory vs register forms show the APX 2-op/3-op split.

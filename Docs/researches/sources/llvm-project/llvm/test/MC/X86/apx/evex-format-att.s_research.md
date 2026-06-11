# Research: sources/llvm-project/llvm/test/MC/X86/apx/evex-format-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/evex-format-att.s`
- Purpose: Format-focused AT&T test that samples many instruction classes to verify EVEX/APX encoding layouts across ModRM categories (`MRMDestMem`, `MRMSrcMem`, `MRM0m`...`MRM7r`, CC forms, NoCD8 forms).
- Important details: It mixes vector instructions with APX scalar integer ops (`addq`, `cfcmovbq`, `cmpbexadd`, `bzhiq`, `setzuo`, `negq/notq`) to ensure shared encoder tables produce correct bytes for each addressing/operand template. Integration role is regression coverage for the encoder’s format abstractions rather than single instructions; study note is that comments name the internal instruction format class being exercised.

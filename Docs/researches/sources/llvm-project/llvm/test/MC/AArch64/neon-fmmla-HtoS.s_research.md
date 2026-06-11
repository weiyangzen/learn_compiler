# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla-HtoS.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-fmmla-HtoS.s`
Purpose: positive assembler/disassembler regression test for `fmmla v?.4s, v?.8h, v?.8h` under `+f16f32mm`. Important configuration mirrors the stronger `fdot` pattern: encoding checks, missing-feature error checks, known/unknown objdump behavior, and round-trip re-disassembly. Integration role is to lock down opcode bytes and feature predicates for the H-to-S matrix multiply path; risk is limited register-pattern diversity and no invalid syntax in-file. Study note: this file pairs directly with the preceding diagnostics file and together define the accepted operand shape.

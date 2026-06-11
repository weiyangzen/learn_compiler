# Research: sources/llvm-project/llvm/test/MC/X86/RDSEED-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDSEED-32.s`
- Purpose: minimal 32-bit encoding test for `rdseedl`.
- Important coverage: one register destination using opcode-group variant `/7` (`0f c7 f8`).
- Integration role and risks: pins the `rdseed` subopcode distinct from `rdrand`, but only in one width.

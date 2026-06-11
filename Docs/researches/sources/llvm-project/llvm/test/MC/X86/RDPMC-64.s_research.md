# Research: sources/llvm-project/llvm/test/MC/X86/RDPMC-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDPMC-64.s`
- Purpose: 64-bit counterpart of the `rdpmc` encoding test.
- Important coverage: confirms identical encoding under `x86_64-unknown-unknown`.
- Integration role and risks: same narrow role as the 32-bit file; no operand, relocation, or disassembly edge cases.

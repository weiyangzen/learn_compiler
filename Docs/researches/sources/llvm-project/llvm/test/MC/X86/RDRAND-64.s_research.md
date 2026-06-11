# Research: sources/llvm-project/llvm/test/MC/X86/RDRAND-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDRAND-64.s`
- Purpose: x86-64 `rdrand` encoding coverage for 16-, 32-, and 64-bit destination sizes.
- Important coverage: `%r13w`, `%r13d`, `%r13` show prefix interaction among `66`, REX, and opcode `0f c7 /6`.
- Integration role and study notes: useful reference for destination-size spelling in LLVM AT&T syntax. No memory forms exist, so the file is appropriately small.

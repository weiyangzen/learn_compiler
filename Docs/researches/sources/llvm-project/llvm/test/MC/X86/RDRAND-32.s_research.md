# Research: sources/llvm-project/llvm/test/MC/X86/RDRAND-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/RDRAND-32.s`
- Purpose: minimal 32-bit encoding test for `rdrandl`.
- Important coverage: one destination register form, opcode `0f c7 /6` manifested as `0f c7 f0`.
- Integration role and risks: enough to pin mnemonic-to-opcode mapping, but not size variants or feature diagnostics.

# Research: sources/llvm-project/llvm/test/MC/X86/POPCNT-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/POPCNT-32.s`
- Purpose: verifies 32-bit `popcnt` encodings for word and dword operand sizes.
- Important coverage: register-register and memory-source forms; multiple addressing modes (`4096(%eax)`, base+index, base+index*4); prefix interactions are explicit: `f3` for POPCNT and `66 f3` for 16-bit.
- Integration role and study notes: useful reference for operand-size selection in MC. It does not test 64-bit `popcntq`, feature checks, or semantic aliases.

# Research: sources/llvm-project/llvm/test/MC/X86/AES-32.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AES-32.s`
Purpose: 32-bit x86 AES-NI encoding test across many addressing modes and register forms. Important instructions are `aesdec`, `aesdeclast`, `aesenc`, `aesenclast`, `aesimc`, and `aeskeygenassist`; coverage includes absolute disp32, base/index/scale addressing, memory vs register source forms, and immediate handling for `aeskeygenassist`. Risk: very large golden byte surface. Study note: this is a strong reference for 32-bit ModRM/SIB formation around AES instructions.

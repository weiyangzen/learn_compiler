# Research: sources/llvm-project/llvm/test/MC/X86/SSE_PREFETCH-64.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SSE_PREFETCH-64.s`
- Purpose: 64-bit prefetch hint encoding coverage.
- Important coverage: same four prefetch mnemonics, with x86-64 address forms and signed byte displacements.
- Configuration/details: validates `0f 18` opcode-extension mapping under 64-bit ModRM/SIB rules.
- Dependencies: X86-64 MC encoder and FileCheck.
- Integration role: ensures memory-address lowering stays correct for one-byte hint sub-opcodes that are easy to alias incorrectly.
- Risks/study notes: limited to canonical forms; no AVX-prefetch or newer hint families appear here.

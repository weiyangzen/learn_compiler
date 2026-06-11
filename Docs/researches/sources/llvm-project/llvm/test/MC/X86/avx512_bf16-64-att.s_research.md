# Research: sources/llvm-project/llvm/test/MC/X86/avx512_bf16-64-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-64-att.s`
- Purpose: 64-bit AT&T syntax BF16 base-instruction regression suite.
- Key coverage: same BF16 trio as the 32-bit file, but with high registers (`%zmm28`..`%zmm30`) and 64-bit addressing/bases.
- Important configuration: `x86_64-unknown-unknown`; exercises EVEX register-extension bits and 64-bit SIB encodings.
- Notable cases: broadcasts `{1to16}`, masked-zeroing, large displacements, and nontrivial base/index combos like `(%rbp,%r14,8)`.
- Integration role: ensures BF16 support remains correct when both high vector registers and 64-bit address forms are involved.
- Risks/study notes: good file for studying how EVEX prefix bytes change with extended register numbers.

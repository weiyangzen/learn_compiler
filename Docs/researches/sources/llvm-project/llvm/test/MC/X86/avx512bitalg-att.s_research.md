# Research: sources/llvm-project/llvm/test/MC/X86/avx512bitalg-att.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512bitalg-att.s`
- Purpose: AT&T syntax regression for AVX-512 BITALG instructions.
- Key coverage: `vpopcntb`, `vpopcntw`, and `vpshufbitqmb`; register and memory forms, masking, and large positive/negative displacements.
- Important configuration: simple `llvm-mc -triple x86_64 -show-encoding`.
- Notable symbols: `vpshufbitqmb` writes to a mask register destination, so the file also checks mixed vector/mask operand formatting.
- Integration role: locks down EVEX encodings for BITALG and mask-producing operations in AT&T syntax.
- Risks/study notes: concentrated on encoding breadth rather than feature interactions; displacement edge cases are the most important regression traps here.

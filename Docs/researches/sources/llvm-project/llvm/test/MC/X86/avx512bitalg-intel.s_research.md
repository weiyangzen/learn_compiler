# Research: sources/llvm-project/llvm/test/MC/X86/avx512bitalg-intel.s

Source group: `group-006975-fd36f03c48ac`
Grouped report: `Docs/researches/groups/group-006975-fd36f03c48ac_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512bitalg-intel.s`
- Purpose: Intel-syntax mirror for AVX-512 BITALG MC tests.
- Key coverage: same `vpopcntb/w` and `vpshufbitqmb` space, with Intel operand order and `zmmword ptr` memory syntax.
- Important configuration: Intel syntax enabled and printed variant fixed with `-output-asm-variant=1`.
- Dependencies: same encoder plus Intel parser/printer normalization.
- Integration role: ensures BITALG instructions are consistently supported across both assembly dialects.
- Risks/study notes: the useful comparison point is mask-destination syntax for `vpshufbitqmb`, which differs more visibly between dialects than the popcount ops.

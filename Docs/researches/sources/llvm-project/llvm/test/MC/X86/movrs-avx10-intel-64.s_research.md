# Research: sources/llvm-project/llvm/test/MC/X86/movrs-avx10-intel-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/movrs-avx10-intel-64.s`
Purpose: Intel-syntax mirror of AVX10 `vmovrs*` coverage, checking operand order and `zmmword ptr` rendering. Important config: `-x86-asm-syntax=intel -output-asm-variant=1`; same mask/zero and displacement cases as AT&T. Integration role: parser/printer parity for AVX10 loads; risk is Intel-specific memory or decoration formatting regressions.

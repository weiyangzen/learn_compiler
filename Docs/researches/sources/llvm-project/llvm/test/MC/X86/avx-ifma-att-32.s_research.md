# Research: sources/llvm-project/llvm/test/MC/X86/avx-ifma-att-32.s

Source group: `group-006966-f2e08ce374cc`
Grouped report: `Docs/researches/groups/group-006966-f2e08ce374cc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx-ifma-att-32.s`
Purpose: 32-bit AT&T-syntax encoding test for AVX-IFMA instructions `vpmadd52huq` and `vpmadd52luq`. Important symbols/configuration are the explicit `{vex}` prefix, `-mattr=+avxifma`, and operand variants across `xmm`/`ymm`, plain memory, SIB forms, and displacement boundary cases like `4064`/`-4096` for `ymm` and `2032`/`-2048` for `xmm`. Dependencies are `llvm-mc` and `FileCheck`; the test checks exact VEX bytes and printed AT&T syntax. Integration role: ensures AVX-IFMA is accepted only when enabled and that 32-bit address encoding and vector-width-dependent compressed displacement behavior are correct. Risks/study notes: the file targets encoding correctness only, so semantic execution is untested; focus on how AT&T operand order maps onto identical encodings seen again in Intel-syntax companions.

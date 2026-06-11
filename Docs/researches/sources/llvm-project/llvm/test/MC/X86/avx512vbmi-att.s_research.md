# Research: sources/llvm-project/llvm/test/MC/X86/avx512vbmi-att.s

Source group: `group-006980-f5007c6d9c99`
Grouped report: `Docs/researches/groups/group-006980-f5007c6d9c99_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vbmi-att.s`
This file is a broad AT&T-syntax encoding suite for AVX512 VBMI instructions `vpermb`, `vpermt2b`, `vpermi2b`, and `vpmultishiftqb` across XMM/YMM/ZMM widths. Important patterns are width-specific masking/zeroing, register-high-number coverage (`%xmm28`..`%zmm30`), memory operands with disp8 vs full displacement boundaries, and broadcast forms for `vpmultishiftqb` (`{1to2}`, `{1to4}`, `{1to8}`) that depend on vector width. Its integration role is to verify the EVEX encoding tables for byte-permute and multishift instructions, including tuple-type scaling and AT&T operand order for the two permute families. Risks: the file is repetitive and therefore robust against many regressions but also prone to blind spots if a whole operand class is omitted; it checks encoding only, not aliasing/decoding. Study note: the repeated boundary values (`2032/2048`, `4064/4096`, `8128/8192`) are a direct guide to EVEX compressed displacement scaling by width.

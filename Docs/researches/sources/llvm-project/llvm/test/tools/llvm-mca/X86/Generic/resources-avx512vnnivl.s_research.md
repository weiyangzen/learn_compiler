# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vnnivl.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vnnivl.s`
Purpose: same VNNI coverage as above, but for AVX-512VL XMM/YMM encodings with `{1to4}` and `{1to8}` broadcasts plus mask/zero-mask permutations. Important symbols are the same four VNNI opcodes; XMM memory forms are modeled at 11-cycle latency while YMM memory forms are 12-cycle, with register forms staying `1 uOp / 5 cyc / 1.00 RT`. Dependencies are llvm-mca’s generic scheduler tables and FileCheck’s exact assembly rendering of `%k1`/`{z}`. Risks/study notes: this file is useful for spotting width-sensitive latency differences and verifying that VL masking does not add extra uOps or change port pressure.

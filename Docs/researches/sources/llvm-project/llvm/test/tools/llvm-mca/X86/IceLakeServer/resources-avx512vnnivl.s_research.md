# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vnnivl.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vnnivl.s`
Purpose: same VNNI scheduling regression, but for AVX-512VL XMM/YMM encodings. Important symbols/config: same four dot-product mnemonics, with XMM `1to4` and YMM `1to8` broadcasts plus `{k1}`/`{z}` masking; register forms remain 1 uOp, 5-cycle latency, 0.50 throughput, while XMM memory forms are 11-cycle latency and YMM memory forms 12-cycle. Dependencies/integration: validates that the VL scheduler tables differ slightly by width but keep identical resource patterns across mnemonic families. Risks/study notes: the resource summary asserts dual compute-port use for reg-reg VL forms, unlike the ZMM VNNI file’s Port0/Port5 pattern; that makes this a sensitive cross-check for width-specific modeling errors.

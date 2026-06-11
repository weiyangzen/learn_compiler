# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-aes.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-aes.s`
This file validates Znver2 instruction-table entries for AES and VAES-adjacent scalar SSE forms: `aesdec`, `aesenc`, `aesimc`, `aeskeygenassist`, and their memory forms. The checks show a clean pattern: register forms are 1 uOp, 4-cycle, 0.50 throughput on `Zn2FPU0/1`, while memory forms keep 1 uOp but extend latency to 11 and consume AGU resources. It serves as a focused crypto-scheduling fixture; study note: the uniformity across mnemonic families makes it easy to spot accidental per-op drift.

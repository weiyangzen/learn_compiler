# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sse42.s

Source group: `group-007169-200710b10ea8`
Grouped report: `Docs/researches/groups/group-007169-200710b10ea8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sse42.s`

- Purpose: validates Znver3 `llvm-mca` modeling for SSE4.2 CRC and packed-string-compare instructions.
- Configuration: same `llvm-mca`/`FileCheck` pipeline as other Znver3 tests, with `x86_64` triple and `-instruction-tables`.
- Important coverage: scalar `crc32{b,w,l,q}` in 32-bit and 64-bit destination variants, `pcmpestri`, `pcmpestrm`, `pcmpistri`, `pcmpistrm`, and `pcmpgtq`, each with register and memory forms where applicable.
- Dependencies/integration: relies on exact instruction-table output and Znver3 resource naming. The CRC instructions are modeled on integer ALU resources, while the packed string compare family is modeled as heavy FP-side consumers with explicit load pressure for memory operands.
- Integration role: protects a small but diverse subset of X86 scheduling data where instruction semantics are unusual: CRC mixes scalar integer datapaths, and `pcmp*str*` instructions have implicit string-comparison behavior but are still represented here strictly as performance-model entries.
- Risks: the `pcmpestr*`/`pcmpistr*` instructions have high uOp counts and relatively low throughput, so even minor tuning in the scheduling model will invalidate many checks. `pcmpgtq` is comparatively simple and may serve as a canary for basic SSE4.2 vector compare scheduling.
- Study notes: memory `crc32*` forms add load pressure and raise latency from `3` to `7`, but throughput stays `1.00`. The packed string compare family is much more expensive: `pcmpestri/m` are `7-12` uOps, while `pcmpistri/m` are cheaper but still multi-uOp. This file cleanly separates integer-side and vector-side Znver3 resource usage.

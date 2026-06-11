# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse42.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse42.s`
- Purpose: tests scalar `crc32`, packed string-compare instructions (`pcmpestr*`, `pcmpistr*`), and `pcmpgtq`.
- Important symbols/configuration: `crc32*` forms are cheap scalar ops with memory variants adding the usual load cost; `pcmpestri/m` and `pcmpistri/m` are much heavier, multi-uOp string-comparison operations with high latency and broad port usage.
- Dependencies/integration: validates Broadwell SSE4.2 string/CRC instruction modeling and the distinction between explicit-length (`pcmpestr*`) and implicit-length (`pcmpistr*`) variants.
- Risks: the packed string instructions have dense, distinctive port distributions and high uOp counts, so even small backend model changes will cause conspicuous diffs; mnemonic canonicalization and immediate syntax are also part of the contract.
- Study notes: this file highlights how SSE4.2 mixes a simple scalar checksum family with some of the most complex SIMD compare/string instructions in the ISA.

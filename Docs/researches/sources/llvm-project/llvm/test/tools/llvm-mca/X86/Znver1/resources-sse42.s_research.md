# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse42.s

Source group: `group-007157-8bc8030e91c7`
Grouped report: `Docs/researches/groups/group-007157-8bc8030e91c7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse42.s`
- Purpose: compact Znver1 test for SSE4.2 CRC instructions, packed string compare instructions, and `pcmpgtq`.
- Important configuration: same `x86_64`/`znver1` `llvm-mca` harness with instruction tables; the file distinguishes 32-bit and 64-bit destination forms for `crc32`.
- Notable visible behavior: `crc32*` ops are modeled as 1 uOp, latency 3, throughput 1.00, using FPU0 in the resource table; string compare instructions (`pcmpestr*`, `pcmpistr*`) all get synthetic `100` latency with no explicit pressure attribution; `pcmpgtq` behaves like a normal compare/shuffle-class vector op.
- Dependencies/integration role: specifically guards uncommon SSE4.2 instructions that are easy to neglect in scheduler data, especially the string-compare family.
- Risks/study notes: the string ops’ special treatment means changes may look “all or nothing”; because the file is small, any output drift is highly visible and likely tied directly to Znver1 scheduling table edits.

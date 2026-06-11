# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse42.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-sse42.s`
- Purpose: verifies SSE4.2 CRC32 instructions, packed string compare instructions (`pcmpestr*`, `pcmpistr*`), and `pcmpgtq`.
- Important config/symbols: CRC32 variants cover 8/16/32/64-bit accumulators; packed-string instructions have high uOp counts and latency and some are side-effect-like in practice though not marked `U` here.
- Dependencies: Lunarlake `llvm-mca`/`FileCheck`.
- Integration role: guards special decoder/scheduler handling for SSE4.2 instructions that are much more complex than ordinary SIMD compares.
- Risks: packed-string instructions dominate scalar port pressure and are likely sensitive to modeling strategy; they are easy places for regressions or placeholder numbers.
- Study notes: CRC32 is cheap but throughput-limited (`1.00`/`1.33`); `pcmpestr*` and `pcmpistr*` are exceptionally heavy and mostly consume scalar ports 00-05, unlike most SIMD ops.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse4a.s

Source group: `group-007157-8bc8030e91c7`
Grouped report: `Docs/researches/groups/group-007157-8bc8030e91c7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-sse4a.s`
- Purpose: Znver1 test for AMD SSE4a instructions (`extrq`, `insertq`) plus non-temporal scalar stores (`movntsd`, `movntss`).
- Important configuration: same `llvm-mca` command; this file is AMD-specific in content even though it uses the generic X86 test harness.
- Notable visible behavior: both register and immediate forms of `extrq`/`insertq` are checked separately; non-temporal scalar stores are store-only forms with throughput 1.00 and AGU + FPU pressure.
- Dependencies/integration role: validates Zen 1 modeling for an AMD-only extension set that should not be conflated with Intel SSE4.1/4.2 behavior.
- Risks/study notes: tiny file but important because SSE4a is niche; any mismatch here likely indicates backend coverage gaps rather than ordinary instruction-table churn.

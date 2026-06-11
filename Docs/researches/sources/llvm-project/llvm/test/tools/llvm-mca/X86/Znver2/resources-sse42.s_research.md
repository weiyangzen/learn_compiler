# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse42.s

Source group: `group-007161-32c52a69de34`
Grouped report: `Docs/researches/groups/group-007161-32c52a69de34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse42.s`
Purpose and integration: validates the smaller SSE4.2 set on Znver2, mainly CRC32 and packed-string compare instructions plus `pcmpgtq`. This is a focused regression around instructions that often have special lowering/printing behavior.

Important symbols/configuration: opcode coverage is `crc32b/w/l/q`, `pcmpestri/pcmpestrm`, `pcmpistri/pcmpistrm`, and `pcmpgtq`, under the standard x86_64 Znver2 `llvm-mca` harness.

Dependencies: depends on LLVM accepting and printing both 32-bit and 64-bit CRC forms in x86_64 mode, and on `llvm-mca` exposing the very high-latency placeholder modeling for the packed-string compare family.

Risks and study notes: the `pcmpestr*`/`pcmpistr*` instructions are checked mostly as “present with fixed huge latency” rather than as nuanced port-usage tests; that makes them good sentinels for table regressions but poor indicators of realistic execution cost. CRC32 is a clearer datapoint: single-uop, 1.00 throughput, memory form adds only load-side overhead.

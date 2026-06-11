# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse2.s

Source group: `group-007146-98ada44e7226`
Grouped report: `Docs/researches/groups/group-007146-98ada44e7226_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-sse2.s`
- Purpose: exhaustive `llvm-mca` regression for SSE2 on Skylake client, covering scalar/vector FP, integer SIMD, MMX/XMM moves, fences, cache ops, and non-temporal stores in both register and memory forms.
- Important configuration: `# RUN: llvm-mca -mtriple=x86_64-unknown-unknown -mcpu=skylake -instruction-tables | FileCheck`; checks validate instruction table columns (`#uOps`, `Latency`, `RThroughput`, `MayLoad`, `MayStore`, `HasSideEffects`) plus per-resource pressure for `SKLDivider`, `SKLFPDivider`, and `SKLPort0-7`.
- Important symbols/patterns: immediate compare forms are canonicalized in output (`cmppd $0` checked as `cmpeqpd`, `cmpsd $0` as `cmpeqsd`); some destination register widths are normalized in checks (`movmskpd`/`pmovmskb` shown with `%ecx`); side-effecting ops are explicitly marked `U` (`clflush`, `lfence`, `mfence`, `maskmovdqu`).
- Dependencies: depends on llvm-mca’s X86 scheduling model for Skylake, MC-layer instruction aliases/printer canonicalization, and FileCheck’s exact line ordering. Memory-form expectations also depend on modeled load/store port usage (`SKLPort2/3/4/7`).
- Integration role: this is a broad baseline for the SSE2 subset; because it mixes FP divider ops (`div*`, `sqrt*`), integer SIMD, MMX interop, and memory/fence behavior, it catches regressions across multiple backend tables at once.
- Risks and study notes: very brittle by design. Any change in Skylake itinerary data, alias spelling, operand pretty-printing, or resource decomposition will force large check updates. The standout costs are divider-backed ops (`divpd/divsd`, `sqrtpd/sqrtsd`) and special-memory ops (`clflush`, non-temporal stores, `maskmovdqu`), which are useful anchors when studying how llvm-mca models non-ALU behavior.

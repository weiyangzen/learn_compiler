# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-f16c.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-f16c.s`
- Purpose: validates F16C half-precision convert instructions `vcvtph2ps` and `vcvtps2ph` for XMM/YMM and register/load/store forms.
- Important symbols/config: checks distinguish vector width and direction; stores (`vcvtps2ph ... (%rax)`) are 4-uOp instructions with store pressure on ports 4/5/7.
- Dependencies/integration: relies on AVX/F16C decoding, SKX floating-point scheduling, and store folding.
- Risks/study notes: width changes mostly affect latency, not throughput. The register-result and memory-result forms differ materially, so this file guards both conversion and store-resource modeling.

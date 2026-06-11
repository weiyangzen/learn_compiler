# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse41.s

Source group: `group-007161-32c52a69de34`
Grouped report: `Docs/researches/groups/group-007161-32c52a69de34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-sse41.s`
Purpose and integration: exercises SSE4.1 scheduling/resource metadata for Znver2, especially blend, insert/extract, widening/narrowing moves, packed min/max, dot-product, test, round, and integer multiply instructions.

Important symbols/configuration: notable opcodes are `blend*`, `blendv*`, `dppd/dpps`, `extractps`, `insertps`, `movntdqa`, `mpsadbw`, `packusdw`, `pblendvb/pblendw`, `pcmpeqq`, `pextr*`, `pinsr*`, `phminposuw`, `pmovsx*`, `pmovzx*`, `pmuldq/pmulld`, `ptest`, and `round*`.

Dependencies: same `llvm-mca` + `FileCheck` pipeline; relies on LLVM’s canonical printer for implicit-mask forms (`blendvpd`/`blendvps` and `pblendvb` checks spell out the implicit `%xmm0` mask operand).

Risks and study notes: several instructions use conspicuously large modeled latencies (`dppd`, `mpsadbw`, many string-like complex ops), making them sensitive to scheduling-model retuning. Store-extract forms (`extractps`, `pextr*`) are also a good study case because they become 2-uop operations with strong AGU pressure, unlike the register-destination variants.

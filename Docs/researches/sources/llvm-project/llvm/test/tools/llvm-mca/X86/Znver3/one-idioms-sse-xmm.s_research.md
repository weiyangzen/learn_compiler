# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/one-idioms-sse-xmm.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/one-idioms-sse-xmm.s`
- Purpose: SSE XMM analogue of the one-idiom tests, using non-VEX `pcmpeq*` plus `padd*`.
- Important symbols/configuration: four regions, including `pcmpeqq/paddq`; same Znver3 `llvm-mca` options as the AVX and MMX variants.
- Dependencies: SSE/XMM scheduling model, FP physical register file statistics, and `FileCheck`.
- Integration role: verifies that the legacy SSE encodings still receive the same throughput/latency treatment as AVX for these self-compare idioms.
- Risks: encoding-specific decode/uOp mapping bugs could make SSE diverge from AVX even when the data path should be identical.
- Study notes: unlike the AVX XMM file, `pcmpeqq` remains at 0.25 reciprocal throughput here, so the qword compare width/encoding combination is worth watching when scheduler data changes.

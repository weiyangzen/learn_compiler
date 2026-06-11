# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-f16c.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-f16c.s`
This file covers F16C conversions: `vcvtph2ps` and `vcvtps2ph`, scalar-width source packed into XMM/YMM results and store forms for half-precision output. Important checks distinguish register conversions from memory loads/stores and show the store forms as 4-uOp operations with port 4/7 involvement. Integration role is to guard the mixed FP-convert pipeline description for Skylake, especially half-precision round-trip support. Study note: widening to YMM raises latency but not throughput much; risk is that conversion/store decomposition is easy to mis-model.

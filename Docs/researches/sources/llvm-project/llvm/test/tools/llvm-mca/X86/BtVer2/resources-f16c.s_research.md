# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-f16c.s

Source group: `group-007100-b16890c66fee`
Grouped report: `Docs/researches/groups/group-007100-b16890c66fee_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-f16c.s`
- Purpose: checks BtVer2 scheduling for F16C conversions: `vcvtph2ps` and `vcvtps2ph`, across XMM/YMM and register/store destinations.
- Key configuration: minimal instruction set, but it spans the important widening/narrowing and vector-width cases. Expectations include resource breakdown, not just latency.
- Visible behavior: `vcvtph2ps` is 1 uOp for XMM and 2 for YMM, with memory forms adding load latency. `vcvtps2ph` is asymmetric: XMM source is cheap, but YMM source jumps to 3 uOps and significantly higher latency; store destinations add `MayStore`.
- Dependencies and integration: depends on the BtVer2 FP/vector resource model. Resource usage shows these instructions are not plain ALU ops; they consume FP/vector-special resources such as `JFPU1` and `JSTC`, with YMM `vcvtps2ph` also touching `JFPA`/`JFPM`.
- Risks: widening and narrowing are not symmetric, so backend changes that “simplify” one from the other could be wrong. The YMM narrowing path is the most fragile/high-signal case here.
- Study notes: this file is a good quick probe for whether BtVer2 models scalar/vector format conversion as distinct from ordinary AVX math, especially for half-precision packing.

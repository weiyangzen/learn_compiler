# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-sse41.s

Source group: `group-007093-96cd76ee06a6`
Grouped report: `Docs/researches/groups/group-007093-96cd76ee06a6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-sse41.s`
- Purpose: BdVer2 test coverage for SSE4.1 instructions, especially blends, dot products, extraction/insertion, min/max extensions, sign/zero-extend moves, rounding, and newer packed integer ops.
- Key configuration: same `llvm-mca`/`FileCheck` structure; runs on `x86_64` with `-mcpu=bdver2`.
- Important symbols/data: notable instructions include extremely expensive `dppd`/`dpps`, `mpsadbw`, `pmulld`, `movntdqa`, and scalar extract/insert families (`extractps`, `pextr*`, `pinsr*`); checks validate both raw metrics and pressure distribution.
- Dependencies/integration: exercises newer ISA decoding plus scheduler aliasing, e.g. vector-mask blend forms are printed with explicit duplicated source operands in checks (`blendvpd %xmm0, %xmm0, %xmm2`).
- Notable patterns: many SSE4.1 convenience ops are cheap one-uop transforms, but dot-product and SAD-style instructions explode in uOp count and FP/SIMD pressure; memory-form `pextr*` become stores and hit `PdStore`, while `pinsr*` memory forms are load-fed.
- Risks/study notes: this file is valuable for identifying where “single instruction” abstractions are internally expensive on BdVer2; canonicalized printed forms and store-form extraction checks are likely change points if asm printing or instruction selection rules shift.

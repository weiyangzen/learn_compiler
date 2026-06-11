# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-mmx.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-mmx.s`
- Purpose: broad MMX scheduling/resource regression on SLM, spanning data movement, packed arithmetic, compares, shifts, unpacks, and `emms`.
- Important configuration: register and memory forms are paired throughout; shift instructions also cover immediate, register, and memory-source variants.
- Important symbols/data: `emms` is explicitly expensive and side-effecting (`9` uOps, latency `10`); common MMX ALU ops are typically `1` uOp and either throughput `0.50` or `1.00`; variable shifts are slower than immediate shifts. Resource checks split work mainly across `SLM_FPC_RSV0/1`, with MMX/GPR moves on `SLM_IEC_RSV*` and memory forms on `SLM_MEC_RSV`.
- Dependencies: `llvm-mca`’s older MMX/FP-domain modeling and X86 MMX instruction decoding.
- Integration role: protects legacy SIMD support that still matters to disassemblers, analyzers, and ABI-adjacent tooling even if not common in new code.
- Risks/study notes: MMX mixes integer and FP-domain-like resources in the model, so this file is useful for spotting domain-placement regressions. `movd`/`movq` forms are especially informative because they bridge MMX with GPRs and memory.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sse2.s

Source group: `group-007111-aac5b65384cd`
Grouped report: `Docs/researches/groups/group-007111-aac5b65384cd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-sse2.s`
- Purpose: validates `llvm-mca` resource/latency tables for SSE2 instructions on the same generic x86-64 target.
- Important coverage: packed/scalar double FP (`addpd/addsd`, `mulpd/mulsd`, `divpd/divsd`, `sqrtpd/sqrtsd`), wide conversion families (`cvt*pd/*ps/*dq/*pi/*sd/*ss`), fences (`lfence/mfence`), cache op `clflush`, aligned/unaligned/data moves, non-temporal stores, MMX<->XMM transfers, and a broad SIMD integer set (`padd*`, `psub*`, `pack*`, `pmul*`, `psll*/psrl*/psra*`, `punpck*`, `pcmpeq*`, `pcmpgt*`).
- Important visible details: check output distinguishes register, load, and store forms; many packed integer ops are modeled as 1 uop with `0.50` throughput, while FP divide/sqrt route heavily through `SBFPDivider`. `movdqa/movdqu/movq` include surprising `0.33` throughput expectations for register forms.
- Dependencies/integration: same `llvm-mca` + `FileCheck` pipeline; the test is effectively a golden file for the generic scheduling tables and asm printer canonicalization.
- Risks/study notes: broadest file in the subset, so failures here can come from parser aliases, register-width handling, or scheduling changes. Because it mixes MMX and XMM encodings plus memory forms, it is useful for spotting inconsistencies between legacy and SSE2 code paths.

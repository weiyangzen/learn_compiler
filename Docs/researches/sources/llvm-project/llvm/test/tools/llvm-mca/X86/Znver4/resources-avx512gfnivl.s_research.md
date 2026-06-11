# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512gfnivl.s

Source group: `group-007177-355f50012bd9`
Grouped report: `Docs/researches/groups/group-007177-355f50012bd9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512gfnivl.s`
- Purpose: VL companion to the GFNI test above, covering `xmm` and `ymm` forms on Zen 4.
- Configuration: same `llvm-mca`/`FileCheck` pipeline, but for AVX-512VL encodings and broadcast-memory forms such as `(%rax){1to2}` and `(%rax){1to4}`.
- Important symbols: the same GFNI trio as the full-width file, now split across XMM/YMM widths with mask and zero-mask variants.
- Dependencies/integration role: regression-checks that the Znver4 model scales correctly from ZMM to VL forms and that parser/scheduler handling of EVEX VL encodings stays stable.
- Visible performance patterns: affine ops improve to throughput `0.50` on XMM/YMM register forms; `vgf2p8mulb` reaches throughput `0.25` on register VL forms, while memory forms stay load-bound at throughput `0.50` and latency `8`/`10`.
- Risks/study notes: as in the ZMM GFNI file, `vgf2p8affineqb` has repeated unmasked lines where masked coverage would normally be expected; resource totals are higher on FP0/FP3 and `FP45`/load units for memory cases, showing the model treats these as FP-pipe consumers despite their crypto flavor.

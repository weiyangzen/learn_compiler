# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512gfnivl.s

Source group: `group-007120-8177d22bb409`
Grouped report: `Docs/researches/groups/group-007120-8177d22bb409_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512gfnivl.s`
Purpose: VL companion test for Ice Lake GFNI scheduling, covering XMM and YMM encodings instead of ZMM-only forms.
Important symbols/configuration: Same GFNI trio as the non-VL file, but split across XMM/YMM and their broadcast-memory variants (`{1to2}` / `{1to4}` for affine ops). Affine ops keep `0.50` throughput across widths; memory latency rises from `11` cycles on XMM to `12` on YMM. `vgf2p8mulb` stays at `1` uOp and `0.50` throughput for register forms, with `7`/`8` cycle memory latency for XMM/YMM.
Dependencies/integration: Couples LLVM’s VL encodings and Ice Lake scheduler data to the same `llvm-mca`/`FileCheck` pipeline.
Risks: Like the ZMM GFNI test, `vgf2p8affineqb` has duplicated unmasked lines, so masked non-zeroing coverage is incomplete in the visible source. Because widths differ only slightly in the expected numbers, accidental cross-width model conflation is a realistic regression target.
Study notes: Useful for comparing width scaling: port pressure simply doubles across ports 0 and 1 in aggregate iteration totals, while masked forms remain cost-neutral relative to unmasked register forms.

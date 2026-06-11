# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vnnivl.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vnnivl.s`
Same coverage pattern as above, but for AVX-512VL XMM/YMM forms with lane-specific broadcasts (`{1to4}`, `{1to8}`); it asserts lower reciprocal throughput (`0.50`) and dual compute-port pressure on `SPRPort00/01`. Dependencies are llvm-mca’s Sapphire Rapids model and FileCheck exact text output; study note: VL versions are modeled symmetrically across XMM/YMM and across saturation/non-saturation ops, so any asymmetry likely indicates a backend scheduling bug rather than test intent.

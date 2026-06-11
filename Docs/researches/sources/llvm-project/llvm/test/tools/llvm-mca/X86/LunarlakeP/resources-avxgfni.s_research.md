# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-avxgfni.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-avxgfni.s`
- Purpose: tests AVX GFNI encodings on Lunarlake-P with `llvm-mca`, covering `vgf2p8affineinvqb`, `vgf2p8affineqb`, and `vgf2p8mulb` in XMM/YMM register and memory forms.
- Important content: all forms are single-uop in the checked model; affine ops are higher-latency/higher-throughput-cost than `vgf2p8mulb`, and YMM memory forms pick up the expected extra load cost (`MayLoad`, latency 11, throughput 2.33).
- Integration/risk/study: this anchors the AVX vector GFNI scheduling model specifically, complementing the non-AVX GFNI test. Study note: execution is modeled on vector ports 15/16 for register forms, while memory forms add pressure on scalar load ports 8/9/10.

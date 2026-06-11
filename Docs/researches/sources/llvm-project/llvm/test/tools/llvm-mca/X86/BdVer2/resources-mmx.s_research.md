# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-mmx.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-mmx.s`
- Purpose: large regression suite for MMX instructions on BdVer2, spanning moves, packs, arithmetic, comparisons, shifts, unpacking, logic, stores, and `emms`.
- Important symbols/configuration: the `CHECK` table captures wide variation: `movd/movq` reg<->MMX conversions have long latency 11; most arithmetic/logical ops are 1 uOp with latency 2; multiply-like ops (`pmaddwd`, `pmulhw`, `pmullw`) are latency 4; memory forms usually add 5 cycles and load pressure. `emms` is side-effectful.
- Dependencies/integration role: exercises legacy SIMD/MMX scheduling and conversion paths that interact with integer, FP, and memory resources.
- Risks: this file is dense and heterogeneous; MMX support is legacy and easy to regress when refactoring vector itineraries. Side-effect modeling for `emms` and MMX-to-memory stores are especially easy to disturb.
- Study notes: resource usage is distributed across many FP/vector resources (`PdFPFMA`, `PdFPMAL`, `PdFPMMA`, `PdFPU*`, `PdFPXBR`) plus load/store resources. The pressure table is useful for understanding how BdVer2 maps MMX ops onto the floating-point/vector back end rather than integer ALUs.

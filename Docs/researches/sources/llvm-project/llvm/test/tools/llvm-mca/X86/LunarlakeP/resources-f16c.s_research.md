# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-f16c.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-f16c.s`
- Purpose: covers F16C conversion instructions `vcvtph2ps` and `vcvtps2ph` in XMM/YMM, register/memory, and store-result forms.
- Important content: `vcvtph2ps` uses 2 uOps for register XMM/YMM inputs except the YMM memory form, which is modeled as 1 uOp with higher load-side cost; `vcvtps2ph` store forms are marked `MayStore` and add store-resource pressure without increasing latency much.
- Integration/risk/study: this test links floating-point conversion scheduling with store-path modeling. Study note: vector ports 15-18 dominate compute, while the store forms clearly exercise ports 10/11/12/13 plus store-related scalar resources.

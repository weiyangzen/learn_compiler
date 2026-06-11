# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-lea.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-lea.s`
- Purpose: exhaustive addressing-form coverage for `lea` across 16/32/64-bit destinations, varied base/index/scale combinations, and zero, negative, and large positive displacements.
- Important content: all `leaw` forms are modeled as 2 uOps, latency 2, throughput 0.33; all `leal` and `leaq` forms are 1 uOp, latency 1, throughput 1.00, regardless of addressing complexity in this file.
- Integration/risk/study: this is a scheduler normalization test for address-generation handling, especially the width-sensitive split between 16-bit and 32/64-bit forms. The main risk is brittleness if Lunarlake later distinguishes “simple” and “complex” `lea` forms more finely; right now displacement and scale choices shown here do not change the timing class.

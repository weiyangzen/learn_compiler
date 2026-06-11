# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/read-after-ld-3.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/read-after-ld-3.s`
Purpose: regression for PR36951 using simple scalar adds. `addl %edi, %esi` followed by `addl (%rdi), %esi` must simulate as 9 cycles / 3 uOps with the expected throughput split between pre-Skylake and Skylake-family models. Integration role: sanity check for ordinary memory-add dependency handling.

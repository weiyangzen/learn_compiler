# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/bextr-read-after-ld.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/bextr-read-after-ld.s`
Purpose: cross-CPU regression for `bextrl %esi, (%rdi), %eax` after a producer of `%esi`. The important symbols are the per-CPU `RUN` lines and check-prefixes; they lock down total cycles, uOp decomposition, throughput, and timeline shape on Intel, Bulldozer/Jaguar, and Zen models. Study note: this is specifically about read-after-load/read-after-register dependency handling for a memory form of BMI1 `bextr`.

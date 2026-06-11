# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-lzcnt.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-lzcnt.s`
- Purpose: checks `lzcnt` for word/dword/qword register and memory-source variants.
- Important content: register forms are 1 uOp, latency 3, throughput 1.00; memory forms are 2 uOps, latency 7, throughput 1.00 with added load pressure on ports 20/21/22.
- Integration/risk/study: this is a compact scalar bit-manipulation scheduler test, useful as a baseline against BMI/LZCNT-class instructions. The visible invariant is full uniformity across widths aside from operand-size spelling.

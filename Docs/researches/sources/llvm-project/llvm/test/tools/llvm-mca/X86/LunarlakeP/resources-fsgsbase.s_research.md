# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-fsgsbase.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-fsgsbase.s`
- Purpose: tests `rdfsbase`, `rdgsbase`, `wrfsbase`, and `wrgsbase` for 32-bit and 64-bit operands.
- Important content: all eight forms are modeled identically as 1 uOp, latency 100, throughput 0.17, with both load and store flags and `HasSideEffects (U)`.
- Integration/risk/study: this is a good example of architectural state instructions being deliberately modeled as expensive and side-effecting rather than ordinary register moves. Uniform treatment across read/write and width variants is the main invariant being checked.

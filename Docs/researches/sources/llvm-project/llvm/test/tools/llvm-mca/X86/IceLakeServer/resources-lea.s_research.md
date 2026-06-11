# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-lea.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-lea.s`
Purpose: exhaustive LEA syntax/scheduling matrix. Important coverage: 16/32/64-bit destinations, 32/64-bit bases and indexes, displacements `0`, `-16`, `1024`, and scale factors implicit/1/2; every form is asserted as 1 uOp, 1-cycle latency, 0.50 throughput. Dependencies/integration: stresses assembler normalization and confirms Ice Lake treats these addressing computations uniformly. Risks/study notes: many source lines are syntactic variants that normalize to the same checked spelling, so this file is brittle to formatting changes but very strong at detecting LEA special-case scheduling regressions.

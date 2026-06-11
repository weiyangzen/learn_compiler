# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-clflushopt.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-clflushopt.s`
- Purpose: single-instruction test for `clflushopt` on Znver1.
- Important symbols/configuration: `clflushopt (%rax)` is asserted as 1 uop, latency 4, throughput 0.50, with both load/store flags and side effects.
- Dependencies/integration role: ensures MCA treats cache-line flush as a side-effecting memory operation rather than ordinary load/store math.
- Risks: single-case coverage means operand-class or privilege-related modeling bugs would not be caught here.
- Study notes: only AGU resources are charged, matching address-generation-heavy behavior rather than ALU/FPU execution.

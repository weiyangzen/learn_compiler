# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-movbe.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-movbe.s`
- Purpose: tests byte-swapping memory transfers via `movbe` for 16/32/64-bit widths.
- Important symbols/configuration: store forms are 3 uOps, latency 2, throughput 1.00; load forms are 2 uOps, latency 6, throughput 0.50.
- Dependencies/integration: validates Broadwell treatment of endian-converting moves as more expensive than plain loads/stores, including extra store-port and execution-port use.
- Risks: these instructions are easy to accidentally fold into normal move modeling; width uniformity is part of the expected behavior here.
- Study notes: concise example of a data-movement instruction whose backend cost includes transformation work, not just memory access.

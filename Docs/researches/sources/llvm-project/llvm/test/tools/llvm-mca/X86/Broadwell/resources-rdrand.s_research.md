# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-rdrand.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-rdrand.s`
- Purpose: validates `rdrand` in 16/32/64-bit forms.
- Important symbols/configuration: all forms are 5 uOps, latency 9, throughput 1.00, and marked with side effects.
- Dependencies/integration: depends on special instruction modeling for hardware RNG, with pressure spread across ports 0/1/2/3/5/6.
- Risks: side-effect marking and multi-uOp accounting are both important; if RNG instructions are reclassified as serialization-like or microcoded differently, the golden rows will shift.
- Study notes: contrasts well with `rdseed`: `rdrand` is much heavier in uOps but far lower in modeled latency.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-rdrand.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-rdrand.s`
Purpose: validates placeholder Znver4 modeling for hardware RNG instruction `rdrand` in 16/32/64-bit destination sizes.

Important symbols/configuration: three single-register forms; same instruction-table check structure.

Dependencies/integration: scheduler entries for special side-effecting entropy instructions.

Observed model behavior: every form is modeled identically as `100` uOps, latency `100`, throughput `25.00`, with `HasSideEffects` and all pressure on ALU resources only.

Risks/study notes: these are clearly non-measured fallback costs. The file exists to pin that policy and avoid accidental omission or zero-cost modeling.

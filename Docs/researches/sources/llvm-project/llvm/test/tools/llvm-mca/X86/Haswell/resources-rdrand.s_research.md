# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-rdrand.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-rdrand.s`
Purpose: validates instruction-table entries for `rdrand` in 16/32/64-bit destination sizes. Important symbols are the `HasSideEffects (U)` flags and the unusual cost profile: `17` uOps, latency `1`, reciprocal throughput `5.33`. Dependencies are `llvm-mca`, FileCheck, and the Haswell model for hardware RNG instructions. Risks: the model is necessarily approximate relative to real hardware availability/stall behavior, and no carry-flag success/failure semantics are exercised. Study notes: all widths share identical modeled resource usage, dominated by ports 0, 1, and 5 with some load-port pressure despite no explicit memory operand.

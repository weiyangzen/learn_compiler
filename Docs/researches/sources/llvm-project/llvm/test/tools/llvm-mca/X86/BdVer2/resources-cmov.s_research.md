# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-cmov.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-cmov.s`
- Purpose: broad regression matrix for conditional-move instructions on BdVer2 across all conditions, widths, and register vs memory sources.
- Important symbols/configuration: covers 16 predicates for each of 16/32/64-bit `cmov*`; register-source forms are uniformly 1 uOp, latency 1, throughput 0.50. Memory-source forms are mostly 1 uOp with latency 5 and throughput 1.50, but some predicates (`be/a`, `l/ge/le/g`) are modeled as 2 uOps.
- Dependencies/integration role: validates that `llvm-mca` preserves per-condition scheduling differences instead of collapsing all `cmov` forms together.
- Risks: this file is sensitive both to formatting and to subtle condition-code itinerary splits. The asymmetry where some memory predicates take 2 uOps is easy to accidentally erase.
- Study notes: register forms always split evenly across `PdEX0`/`PdEX1` at `0.50` each. Memory forms add `PdAGLU01` and `PdLoad` pressure; the 2-uOp predicate subset also increases execution pressure to `1.50` on both `PdEX0` and `PdEX1`.

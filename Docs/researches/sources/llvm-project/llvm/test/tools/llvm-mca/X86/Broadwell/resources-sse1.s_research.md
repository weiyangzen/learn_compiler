# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse1.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-sse1.s`
- Purpose: broad SSE1 regression file covering scalar/vector FP arithmetic, comparisons, conversions, loads/stores, MMX interop, prefetch hints, fences, reciprocals, square roots, and control-register moves (`ldmxcsr/stmxcsr`).
- Important symbols/configuration: mixes normal ALU/vector ops with side-effecting instructions (`ldmxcsr`, `sfence`, `movntq`); division/sqrt use `BWFPDivider`; many move/logic ops are 1 uOp while conversion and horizontal-ish control operations vary more.
- Dependencies/integration: validates Broadwell SSE1 tables, including legacy MMX/SSE crossover instructions and special memory-hint/control instructions.
- Risks: this file combines many unrelated instruction classes, so backend changes in FP divider timing, memory-ordering instructions, or move lowering can all break it; canonicalization of `cmpps/cmpss` to `cmpeq*` is also checked.
- Study notes: strong reference file for understanding how `llvm-mca` mixes classic SSE FP ops with memory-order/control instructions in one instruction-table output.

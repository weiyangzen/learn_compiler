# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-cmpxchg.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-cmpxchg.s`
- Purpose: verifies heavy atomic compare-exchange forms on BdVer2.
- Important symbols/configuration: tests `cmpxchg8b`, `cmpxchg16b`, and their `lock`-prefixed forms. Expected costs are very high: 18/22 uOps and throughput 26.00/69.00.
- Dependencies/integration role: guards the scheduler model for rare but ABI-relevant atomic primitives used by runtimes and lock-free code.
- Risks: the `lock` forms are checked as identical to the unlocked forms in this output, so any future modeling distinction will require bulk check updates. Large uOp counts make this file sensitive to itinerary refactors.
- Study notes: despite being memory RMW instructions, the pressure table attributes everything to `PdEX1`; no separate AGU/load/store pressure is expected in this model output.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-cmpxchg.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-cmpxchg.s`
- Purpose: checks Znver1 modeling for doubleword/quadword compare-and-exchange memory primitives, with and without `lock`.
- Important symbols/configuration: includes `cmpxchg8b`, `cmpxchg16b`, and locked variants; both load and store flags are asserted.
- Dependencies/integration role: regression coverage for complex atomic/microcoded memory instructions in MCA’s X86 backend.
- Risks: `cmpxchg16b` and locked forms are modeled extremely coarsely (`latency 100` or near-empty resource attribution), so the file protects current tables more than it proves fidelity.
- Study notes: `cmpxchg8b` is modeled as 18 uops with normal AGU/ALU pressure, while `cmpxchg16b` collapses to a synthetic single-uop/100-latency representation.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-lea.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-lea.s`
- Purpose: exhaustive address-generation test for `lea` on Znver1 across operand sizes, base/index combinations, scale 1/2, and displacements `0`, `-16`, `1024`.
- Important symbols/configuration: only `lea` variants appear; `CHECK` output shows a completely uniform model regardless of addressing complexity.
- Dependencies/integration role: guards X86 parser canonicalization of many addressing forms and confirms Znver1’s scheduler treats `lea` as simple integer execution, not memory access.
- Risks: because all forms collapse to the same cost, the test will not catch finer-grained differences if the hardware/backend ever models complex LEAs separately.
- Study notes: every form is 1 uop, latency 1, throughput 0.25 with balanced ALU pressure and no AGU use, matching `lea` as arithmetic address formation.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-rdrand.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-rdrand.s`
- Purpose: validates Znver1 treatment of hardware random-number generation instructions.
- Important symbols/configuration: `rdrandw/l/q` are all side-effecting with latency `100`, throughput 0.25, and no resource usage.
- Dependencies/integration role: regression check for system/entropy instruction support in the X86 MCA pipeline.
- Risks: purely opaque timing model; no attempt is made to capture retry behavior or flag semantics beyond side effects.
- Study notes: this file is about instruction classification and availability, not realistic performance.

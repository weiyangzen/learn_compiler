# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-pclmul.s

Source group: `group-007156-1a501acfa609`
Grouped report: `Docs/researches/groups/group-007156-1a501acfa609_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-pclmul.s`
- Purpose: checks carry-less multiply (`pclmulqdq`) on Znver1 for register and memory source forms.
- Important symbols/configuration: both variants are modeled as 1 uop with latency `100`, throughput 0.25, and memory form adds only the load flag.
- Dependencies/integration role: validates X86 crypto instruction support in MCA and its linkage to Znver1 scheduling tables.
- Risks: absent resource pressure and synthetic latency make this a weak microarchitectural model; it mainly prevents accidental instruction disappearance or class reassignment.
- Study notes: the only differentiated behavior is folded memory load versus register source.

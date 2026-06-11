# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/register-file-statistics.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/register-file-statistics.s`
Purpose: verifies `-register-file-stats` across many X86 sched models with one integer `xor`. Important symbols are the model-specific PRF names and capacities (`Zn4FpPRF`, `Zn4IntegerPRF`, `JIntegerPRF`, etc.), while the invariant behavior is 2 mappings created and max 2 used. Risk: backend PRF renames or capacity retuning will require synchronized updates.

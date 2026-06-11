# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-bmi2.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-bmi2.s`
- Purpose: validates Lunarlake-P scheduling data for BMI2 integer instructions: `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx` in 32-bit and 64-bit, register and memory forms.
- Important content: `mulx` is the standout multi-uop instruction, `pdep`/`pext` are single-uop but throughput-1.00/1.33, and rotate/variable-shift families are cheap register ops with memory forms adding a second uop and load latency.
- Integration/risk/study: this file exercises scalar integer port modeling rather than vector resources. Study note: most BMI2 ops spread over scalar execution ports 0-5, while memory forms consistently add balanced load pressure on ports 20/21/22.

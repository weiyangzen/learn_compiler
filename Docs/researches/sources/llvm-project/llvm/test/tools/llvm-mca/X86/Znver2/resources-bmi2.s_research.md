# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-bmi2.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-bmi2.s`
- Purpose: validates Znver2 modeling for BMI2 instructions: `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, `shrx`.
- Important symbols/config: includes both 32-bit and 64-bit forms and memory-source variants; resource table exposes both ALU and multiplier usage.
- Dependencies/integration: exercises scheduler descriptions where some BMI2 ops behave like ordinary ALU instructions while others (`mulx`) consume `Zn2Multiplier`; this is a direct check of backend itinerary/resource definitions surfaced through `llvm-mca`.
- Notable visible behavior: `bzhi`/`rorx`/`sarx`/`shlx`/`shrx` are modeled as cheap 1-uOp ALU ops, memory forms become 2-uOp loads; `mulx` is distinct at latency `3`, throughput `2.00`, and consumes multiplier bandwidth; `pdep`/`pext` are given `100` latency with no explicit resource pressure.
- Risks/study notes: `pdep`/`pext` numbers are probably coarse placeholders, so this file is especially sensitive to future model refinement; useful contrast file for separating multiplier-backed and opaque BMI2 instructions.

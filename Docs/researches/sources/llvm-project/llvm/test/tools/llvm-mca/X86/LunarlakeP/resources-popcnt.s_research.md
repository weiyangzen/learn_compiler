# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-popcnt.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-popcnt.s`
- Purpose: validates `popcnt` scheduling for 16/32/64-bit register and memory operands.
- Important config/symbols: all register forms are 1 uOp, 3-cycle latency, `0.33` throughput; memory forms become 2 uOps and 7-cycle latency.
- Dependencies: Lunarlake `llvm-mca` model plus `FileCheck`.
- Integration role: provides a small, stable reference for bit-count instruction costs, separated by operand width.
- Risks: width variants are assumed identical except operand size; if width-specific tuning appears later, all three check groups need refresh.
- Study notes: register forms distribute evenly across scalar ports 01/03/05; memory forms add the usual 20/21/22 load pressure.

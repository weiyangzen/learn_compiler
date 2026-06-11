# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-popcnt.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-popcnt.s`
- Purpose: verifies `popcnt` scheduling on BdVer2 for 16/32/64-bit register and memory-source forms.
- Important symbols/configuration: all forms are 1 uOp, latency 4 for register and 8 for memory, throughput 2.00.
- Dependencies/integration role: complements the `lzcnt` and BMI1 count tests to pin down bit-manipulation instruction costs in the processor model.
- Risks: `popcnt` here differs sharply from `lzcnt` in both uOp count and resource split, so shared implementation changes can easily introduce silent regressions.
- Study notes: compute pressure is evenly split across `PdEX0` and `PdEX1`; memory forms add standard AGU/load pressure.

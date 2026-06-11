# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lzcnt.s

Source group: `group-007092-6d74f284e79b`
Grouped report: `Docs/researches/groups/group-007092-6d74f284e79b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/resources-lzcnt.s`
- Purpose: regression test for `lzcnt` forms on BdVer2.
- Important symbols/configuration: covers `lzcntw/l/q` in register and memory-source forms. All forms are 2 uOps with throughput 2.00; register latency is 2, memory latency is 6.
- Dependencies/integration role: validates bit-count instruction modeling distinct from `popcnt` and BMI1 `tzcnt`.
- Risks: `lzcnt`/`tzcnt`/`popcnt` are closely related semantically but modeled differently here; target-model consolidation could accidentally erase those differences.
- Study notes: pressure is concentrated on `PdEX0` only for compute, with memory forms adding AGU/load pressure. There is no `PdEX1` compute pressure in this file.

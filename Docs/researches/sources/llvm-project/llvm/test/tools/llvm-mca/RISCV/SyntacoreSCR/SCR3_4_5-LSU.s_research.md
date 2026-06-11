# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR3_4_5-LSU.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SyntacoreSCR/SCR3_4_5-LSU.s`
- Purpose: validates simple load latency and LSU resource usage across SCR3/4/5, RV32 and RV64.
- Important symbols/config: repeated `lw` from the same base register; check prefixes distinguish SCR3/4 from SCR5 because SCR5 has longer modeled load latency.
- Dependencies/integration: depends on per-core LSU resource naming (`SCR3RV*_LSU`, `SCR4RV*_LSU`, `SCR5RV*_LSU`) and `llvm-mca`’s load markers (`MayLoad` column).
- Risks/study notes: SCR3/4 loads are latency 2, SCR5 loads are latency 3, but throughput remains 1.00 and the block throughput stays 4.0. Same-address loads are treated as pure scheduler events here; this file will not catch memory-dependence or cache-model issues.

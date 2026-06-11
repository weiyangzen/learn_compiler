# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvksh.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvksh.s`
- Purpose: validates SM3 vector crypto (`Zvksh`) scheduling data.
- Important symbols/config: `e32` only; tests `vsm3me.vv` and `vsm3c.vi`; `vsm3me` is notably heavier (latency 6) than `vsm3c` (latency 3), with both scaling by LMUL.
- Dependencies/integration: same `llvm-mca` + `FileCheck` structure, using `SiFiveP800VEXQ0`/`VectorArith`.
- Risks/study notes: good backend sanity check because the two ops do not share identical costs; any accidental table deduplication would be caught.

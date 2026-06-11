# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/reductions.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/reductions.s`
- Purpose: exhaustive X280 throughput/latency matrix for RVV reduction instructions, covering integer, widening integer, FP widening reduction, and FP min/max reductions over many legal `(SEW,LMUL)` pairs.
- Important symbols/config: 206 instructions; repeated `vsetvli` scaffolding; op families include `vred*`, `vwred*`, `vfwredosum/usum`, `vfredmax/min`; comments document excluded illegal combinations.
- Dependencies/integration: heavily depends on X280 vector reduction scheduling tables, legality filtering, and accurate `vsetvli` state interpretation.
- Risks/study notes: highest-maintenance file in this group because it pins hundreds of numeric expectations; strongest value is as a map of how reduction cost grows with LMUL and sometimes explodes for widening FP reductions (`48 -> 1536`).

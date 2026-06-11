# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvkg.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP800/rvv/zvkg.s`
- Purpose: checks GHASH/GCM-related `Zvkg` RVV ops on SiFiveP800.
- Important symbols/config: covers `vghsh.vv` and `vgmul.vv` across multiple `vsetvli` states; includes “Show SEW does not matter” by comparing `e32,m4` and `e64,m4`.
- Dependencies/integration: same `llvm-mca`/`FileCheck` pipeline; mapped onto `SiFiveP800VectorArith`, with special worst cases at small fractional LMUL settings.
- Risks/study notes: unusual result is that `e8/mf8` and `e16/mf4` are modeled like LMUL-8 cost, while `e32+` drops to smaller costs; that is a key clue about how this backend derives effective work from legal element grouping rather than raw SEW alone.

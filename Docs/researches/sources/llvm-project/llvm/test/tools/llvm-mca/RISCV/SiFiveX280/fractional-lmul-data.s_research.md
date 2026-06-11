# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/fractional-lmul-data.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/fractional-lmul-data.s`
- Purpose: validates explicit fractional LMUL data handling for an SEW-sensitive RVV op on X280.
- Important symbols/config: `vdiv.vv` under `e32,mf2` checks `64/64`; under `e8,mf8` checks `16/16`; file notes it is a temporary non-exhaustive legality/perf test.
- Dependencies/integration: relies on LMUL/SEW legality encoded in backend tables and `llvm-mca`’s state tracking via `vsetvli`.
- Risks/study notes: because it spans two fractional settings with different costs, it is a valuable guard against flattening all fractional LMULs to one bucket.

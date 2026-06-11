# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvkg.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvkg.s`
Purpose: P670 scheduling regression for `Zvkg` instructions `vghsh.vv` and `vgmul.vv`.

Important symbols/config: mirrors the P400 structure but uses P600 resource names and dispatch width 4. The instruction metrics remain the same pattern: expensive at `e8/e16`, cheaper at `e32`, with LMUL-based throughput scaling and an `e64,m4` SEW-invariance check.

Dependencies/integration: validates P600 vector crypto scheduling model for GCM helpers. It is a straightforward port of the P400 intent to another core family.

Risks/study notes: total cycles differ slightly from P400 while block throughput stays `72.0`, so this file can catch subtle latency-model changes even when throughput is unchanged. Useful for comparing per-core queueing effects.

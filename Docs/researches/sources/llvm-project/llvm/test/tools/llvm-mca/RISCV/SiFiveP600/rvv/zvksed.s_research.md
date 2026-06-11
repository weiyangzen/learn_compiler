# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvksed.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveP600/rvv/zvksed.s`
Purpose: P670 regression for SM4 vector scheduling (`vsm4k.vi`, `vsm4r.vv`, `vsm4r.vs`).

Important symbols/config: same `e32`-only sweep as P400, with P600 dispatch/resource tables. Expected per-instruction latencies and throughputs match the P400 pattern closely, scaling by LMUL up to `8.00`.

Dependencies/integration: validates P600 vector crypto scheduler entries for SM4. It is useful mainly as an architecture-specific lockfile for performance model behavior.

Risks/study notes: because expected numbers closely match P400, accidental divergence between real scheduler descriptions and duplicated tests is possible. The file’s main value is detecting if P600’s SM4 ops stop using the generic vector execution lane model.

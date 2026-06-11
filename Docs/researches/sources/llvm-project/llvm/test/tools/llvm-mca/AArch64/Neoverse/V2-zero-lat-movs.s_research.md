# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-zero-lat-movs.s

Source group: `group-007048-1b0c30915b68`
Grouped report: `Docs/researches/groups/group-007048-1b0c30915b68_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V2-zero-lat-movs.s`
- Purpose: verifies that several zeroing and plain register-move instructions are modeled as zero-latency on Neoverse V2.
- Important configuration/symbols:
  - `# RUN:` uses `llvm-mca -mtriple=aarch64 -mcpu=neoverse-v2 -instruction-tables`.
  - The body covers integer zero moves (`mov x1, #0`, `mov x1, xzr`, `mov w1, wzr`), FP moves from zero registers (`fmov h1/s1/d1, wzr/xzr`), vector zero immediates (`movi d1, #0`, `movi v1.2d, #0`), and plain register copies (`mov w1, w2`, `mov x1, x2`).
  - `CHECK` asserts `#uOps = 1`, `Latency = 0`, `RThroughput = 0.17` for every listed instruction.
  - Resource tables are also checked, and every instruction is expected to show no resource pressure (`-` in all slots).
- Dependencies:
  - `llvm-mca` instruction-table mode.
  - Neoverse-V2 itinerary/scheduler data for latency and throughput.
  - `FileCheck` exact matching of instruction pretty-printing, including normalized `movi` immediates.
- Integration role: this is a focused microarchitecture-model sanity test. It documents an optimization contract in the scheduling model: these moves should behave as rename/zero-idiom style operations rather than consuming execution resources.
- Risks:
  - Extremely sensitive to how `llvm-mca` prints instructions and resource tables.
  - If the backend reclassifies even one move as using a real unit, this test will fail across latency and pressure assertions simultaneously.
- Study notes:
  - The interesting part is not just zero immediates; plain `mov w1, w2` and `mov x1, x2` are also expected to be zero-latency here.
  - The empty resource-pressure assertions make this stronger than a latency-only test: it checks both dependency-breaking and “no modeled execution-unit usage.”

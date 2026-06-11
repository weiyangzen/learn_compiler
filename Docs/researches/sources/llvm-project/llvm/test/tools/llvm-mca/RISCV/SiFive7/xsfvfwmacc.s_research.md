# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/xsfvfwmacc.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/xsfvfwmacc.s`
Purpose: validates X280 modeling for another SiFive extension op, `sf.vfwmacc.4x4x4`, with `+xsfvfwmaccqqq`.

Important symbols/config: `-mattr='+xsfvfwmaccqqq'` enables the opcode. The test fixes `SEW=e16` and sweeps LMUL from `mf4` to `m4`, asserting opcode name `SF_VFWMACC_4x4x4`, fixed latency `8`, and LMUL-dependent throughput/resource occupancy.

Dependencies/integration: depends on custom-extension instruction definitions and X280 scheduling entries. It fits into the vendor-extension llvm-mca suite that confirms custom matrix-like vector operations are visible to performance analysis.

Risks/study notes: only one SEW and one opcode form are sampled, so any model bug specific to other widths or sibling instructions would not surface here. The main study signal is that scheduler cost scales via VA1 occupancy rather than changing uOp count.

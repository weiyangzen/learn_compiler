# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/xsfvfwmacc.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/xsfvfwmacc.s`
- Purpose: checks X390 modeling for widened floating vector multiply-accumulate `sf.vfwmacc.4x4x4` under `+xsfvfwmaccqqq`.
- Important symbols/config: `vsetvli zero, zero, e16, <mf4|mf2|m1|m2|m4>, ta, ma` then `sf.vfwmacc.4x4x4 v16, v0, v8`; LLVM opcode is `SF_VFWMACC_4x4x4`.
- Dependencies/integration: depends on SiFive X390 vector resources and `FileCheck` output format. It verifies that LMUL-sensitive vector MAC timing is encoded in the machine model.
- Risks/study notes: latency stays 8 cycles, but throughput worsens from `1.00` to `8.00` as LMUL grows, with `VA1` hold windows expanding from `[1,2]` to `[1,9]`. This suggests the model treats work expansion as occupancy scaling rather than deeper per-op latency.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/xsfvfnrclip.s

Source group: `group-007079-993401343a96`
Grouped report: `Docs/researches/groups/group-007079-993401343a96_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/xsfvfnrclip.s`
- Purpose: verifies `sf.vfnrclip.xu.f.qf` scheduling on SiFive X390 with `+xsfvfnrclipxfqf`, across multiple LMUL settings.
- Important symbols/config: repeated `vsetvli a0, zero, e8, <mf8|mf4|mf2|m1|m2>, ta, ma` paired with `sf.vfnrclip.xu.f.qf v4, v8, fa2`. Checks a single LLVM opcode `SF_VFNRCLIP_XU_F_QF`.
- Dependencies/integration: tied to the X390 vector scheduler model and `llvm-mca -instruction-tables=full`; integrates as a microarchitectural contract that LMUL affects occupancy/release timing.
- Risks/study notes: latency/throughput scale with LMUL (`7/1.00` at `mf8` to `19/16.00` at `m2`), while the opcode stays 1 uop. This file is mainly about proving `VA1`, `VA1OrVA2`, and `VCQ` reservation windows expand correctly with vector length.

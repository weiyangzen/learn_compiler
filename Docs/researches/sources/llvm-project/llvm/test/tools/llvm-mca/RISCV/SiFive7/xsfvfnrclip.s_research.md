# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/xsfvfnrclip.s

Source group: `group-007076-3305248872e8`
Grouped report: `Docs/researches/groups/group-007076-3305248872e8_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFive7/xsfvfnrclip.s`
Purpose: checks a SiFive vendor extension instruction, `sf.vfnrclip.xu.f.qf`, on X280 with `+xsfvfnrclipxfqf` enabled.

Important symbols/config: the `RUN` line’s `-mattr='+xsfvfnrclipxfqf'` is the key gate. The test uses `vsetvli a0, zero, e8, ...` and asserts the instruction is recognized as `SF_VFNRCLIP_XU_F_QF` with LMUL-scaled VA1 occupancy and increasing throughput cost from `mf8` through `m2`.

Dependencies/integration: ties together vendor-extension decode, assembler syntax, and the X280 scheduling model for SiFive custom RVV instructions. The use of `a0` rather than `zero` as destination also confirms normal `vsetvli` encoding/printing in this context.

Risks/study notes: coverage is narrow: only `SEW=e8` and LMUL up to `m2` appear, so unsupported or unmodeled combinations are outside this file’s scope. This is mainly a smoke/regression test that the custom instruction exists and scales sanely in the scheduler.

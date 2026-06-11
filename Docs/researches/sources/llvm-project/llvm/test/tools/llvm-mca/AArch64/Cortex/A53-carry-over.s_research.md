# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A53-carry-over.s

Source group: `group-007012-f49b283ddadc`
Grouped report: `Docs/researches/groups/group-007012-f49b283ddadc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A53-carry-over.s`

- Purpose: targeted Cortex-A53 regression for dispatch carry-over behavior on `ldp` with and without writeback. The comments make the intent explicit: `ldp w3, w5, [x10], #4` is expected to decode as “2 uop + 1 uop carry over”, while `ldp w7, w8, [x11]` is “2 uop, no carry over”.
- Important visible configuration: `# RUN:` uses `llvm-mca -mtriple=aarch64 -mcpu=cortex-a53 --timeline --iterations=1`. Unlike the A510 file, this one checks instruction info, resource tables, resource pressure, and timeline for a single 6-instruction block.
- Important symbols/data points: total is `6` instructions, `9` uOps, `8` cycles, dispatch width `2`, block throughput `4.5`. The checked instruction table shows `ldp ... [x10], #4` as `3` uOps and `ldp ... [x11]` as `2` uOps; all `add` instructions are `1` uOp.
- Dependencies/integration role: depends on the A53 machine model’s uop accounting and dispatch rules, plus `FileCheck`. It serves as a narrow regression for microarchitectural bookkeeping rather than broad opcode coverage.
- Resource model visible in checks: the file validates named A53 resources (`A53UnitALU`, `A53UnitLdSt`, etc.) and confirms that only ALU and load/store pressure are exercised here, with `4.00` total pressure on `A53UnitLdSt`.
- Risks: the test is intentionally model-specific and tightly coupled to exact uop decomposition. Any backend change to how writeback is represented internally can break it even if user-visible codegen is unchanged. Because it uses one tiny sequence, it validates one carry-over scenario, not the whole family of A53 load/store behaviors.
- Study notes: the key comparison is not correctness of `ldp` syntax, but dispatch accounting. The timeline shows the writeback `ldp` occupying one more internal slot than the non-writeback form, which is the entire point of the test.

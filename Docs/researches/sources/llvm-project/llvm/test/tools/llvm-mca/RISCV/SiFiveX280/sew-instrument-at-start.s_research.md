# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-at-start.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/sew-instrument-at-start.s`
- Purpose: minimal happy-path SEW instrumentation test.
- Important symbols/config: `LMUL M1` plus `SEW E8` before `vdiv.vv`; checks 128-cycle/throughput divide and truncated timeline due to long execution.
- Dependencies/integration: parser state for both directives and X280 divider model.
- Risks/study notes: basic baseline that later region/middle tests build on; because `vdiv` is long-running, timeline truncation itself is also part of the expected behavior.

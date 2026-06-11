# Research: sources/llvm-project/llvm/test/tools/llvm-mca/SystemZ/stm-lm.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/SystemZ/stm-lm.s`
- Purpose: `llvm-mca` timeline test for SystemZ `stmg`/`lmg` on `z14`.
- Important symbols/config: `# RUN: llvm-mca -mtriple=s390x-linux-gnu -mcpu=z14 -timeline -timeline-max-iterations=3`; checks summary stats, per-instruction info, resource pressure, timeline, and average wait times.
- Dependencies: SystemZ backend, `llvm-mca`, `FileCheck`, Z14 resource model (`Z14_FX*`, `Z14_LSUnit`, etc.).
- Integration role: validates both instruction-table scheduling (`stmg` store-group vs `lmg` load-group) and the timeline/scheduler reporting path.
- Risks: timeline views are fragile because formatting and cycle accounting changes can break them even when semantics stay close.
- Study notes: `stmg` and `lmg` are both `3` uOps, but `lmg` has much higher latency (`10` vs `1`) and dominates LS pressure on `Z14_LSUnit[2.1]`. Wait-time checks show queue buildup across iterations.

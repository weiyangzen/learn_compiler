# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/scheduler-queue-usage.s

Source group: `group-007102-110bd352ae29`
Grouped report: `Docs/researches/groups/group-007102-110bd352ae29_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/scheduler-queue-usage.s`
- Purpose: tests `llvm-mca -scheduler-stats` output, not just instruction timing. It verifies queue-usage reporting for a mixed FP-load/multiply and integer-ALU snippet.
- Important configuration: `vmulps (%rsi), %xmm0, %xmm0` plus `add %rsi, %rsi`; checks queue histograms, named scheduler groups `JALU01`, `JFPU01`, `JLSAGU`, and their average/max/total entries.
- Dependencies and integration: depends on BtVer2 scheduler queue topology and on `llvm-mca`’s queue accounting/report formatting, not only on per-port resource pressure.
- Risks: especially vulnerable to output-format or queue-group renaming changes. Even harmless presentational changes can break it.
- Study notes: the test shows one FP op with load-address generation populating both FP and load/store scheduler queues, while the integer `add` only touches the ALU queue.

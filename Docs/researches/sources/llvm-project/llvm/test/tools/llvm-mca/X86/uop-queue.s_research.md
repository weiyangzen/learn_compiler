# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/uop-queue.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/uop-queue.s`
Purpose: tests `llvm-mca` command-line overrides for micro-op queue size and decoder throughput on Haswell and BTVER2. Important symbols/configuration: repeated four-`add` block, `-iterations=1500`, `-micro-op-queue-size=N`, `-decoder-throughput=N`, and checks on total cycles/uOps-per-cycle rather than timelines. Dependencies/integration: exercises front-end throughput throttling independent of back-end execution, using a 1-uOp instruction stream to make queue/decoder effects obvious. Risks/study notes: the `BTVER2-DEC-2` checks exist without a matching RUN line in the visible file, which suggests either a stale check block or omitted RUN directive.

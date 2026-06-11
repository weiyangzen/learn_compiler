# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/store-throughput.s

Source group: `group-007089-7b73f6ff8bcc`
Grouped report: `Docs/researches/groups/group-007089-7b73f6ff8bcc_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/store-throughput.s`
- Purpose: measures pure store throughput across several operand widths/types using separate `LLVM-MCA-BEGIN/END` regions, then checks scheduler, dispatch, resource, and timeline statistics.
- Important configuration: `llvm-mca` is invoked with `-scheduler-stats -dispatch-stats -iterations=100 -timeline -timeline-max-iterations=1 -noalias=true`; the `-noalias=true` setting intentionally removes memory-alias ambiguity so the test isolates backend store throughput.
- Important symbols/data: six code regions test `movb/movw/movl/movq`, `movd %mm`, and `movaps %xmm` stores. Every store is expected to be `1` uOp, latency `1`, throughput `1.00`, with total block throughput `4.0`, scheduler stalls dominated by `SCHEDQ`, and resource pressure concentrated on `SBPort4` plus split `SBPort23`.
- Dependencies/integration: validates `llvm-mca` region splitting, dispatch/scheduler accounting, timeline rendering (`D/e/E/R` stages), and store-port modeling across GP, MMX, and SSE store encodings.
- Risks: this test is sensitive to queue-size modeling (`SBPortAny` average/max usage), dispatch grouping, and store-pipe resource naming. Because every region expects the same high-level result, even small model changes produce repetitive churn across six near-duplicate blocks.
- Study notes: the visible claim is that store width/type does not change throughput here; the bottleneck is backend store scheduling, not operand class. The identical per-region timelines are the strongest intended assertion.

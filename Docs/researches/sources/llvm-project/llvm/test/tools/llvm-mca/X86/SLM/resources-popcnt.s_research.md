# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-popcnt.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-popcnt.s`
- Purpose: SLM regression for `popcnt` across 16/32/64-bit widths and register vs memory source.
- Important configuration: six instructions only; simple throughput/latency validation.
- Important symbols/data: all register forms are `1` uOp, latency `3`, throughput `1.00`; memory forms become latency `6` and add MEC pressure. Resource usage is on `SLM_IEC_RSV0`.
- Dependencies: `llvm-mca` integer bit-manipulation and load modeling.
- Integration role: sanity check that POPCNT stays a cheap scalar op independent of operand width, with memory cost represented only as added load delay/resource use.
- Risks/study notes: width uniformity is the main invariant; if a future model distinguishes `popcntq`, this file will fail broadly.

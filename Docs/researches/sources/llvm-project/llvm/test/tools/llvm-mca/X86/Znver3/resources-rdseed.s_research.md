# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-rdseed.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-rdseed.s`
Purpose: same style of scheduler regression as `rdrand`, but for `rdseed`. Important visible behavior is identical modeling across widths: `100` uOps, latency `100`, throughput `25.00`, side effects enabled, ALU-only pressure. Integration role is to stabilize treatment of seed-generation instructions in the Znver3 backend. Study note: because this file mirrors `rdrand`, divergence between the two would be easy to spot in review.

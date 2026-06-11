# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sse3.s

Source group: `group-007168-a3d950ab70ed`
Grouped report: `Docs/researches/groups/group-007168-a3d950ab70ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-sse3.s`
Purpose: focused Znver3 test for SSE3 instructions: `addsub*`, horizontal add/sub variants, `lddqu`, duplication moves, and legacy `monitor`/`mwait`. Important results are that `addsub*` behave like normal FP arithmetic, horizontal ops are much heavier (`4` uOps, latency `6`, throughput `2.00`), `lddqu` is modeled as a load-form move, duplication moves are cheap, and `monitor`/`mwait` again use conservative `100`-uOp side-effecting costs. Integration role is filling the SSE3 gap between SSE2 and later extensions while also checking the legacy monitor/wait instruction class. Risk/study note: the file couples ordinary SIMD ops with synthetic-control instructions, so reviewers should separate “real execution-port behavior” from the deliberately inflated wait/monitor placeholders.

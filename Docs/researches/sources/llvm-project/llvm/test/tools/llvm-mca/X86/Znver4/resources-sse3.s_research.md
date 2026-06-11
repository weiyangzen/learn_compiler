# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sse3.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sse3.s`
Purpose: validates Znver4 modeling for SSE3 horizontal/addsub/dup instructions and legacy `monitor`/`mwait`.

Important symbols/configuration: covers `addsubpd/addsubps`, `hadd*`, `hsub*`, `lddqu`, `movddup`, `movshdup`, `movsldup`, plus `monitor` and `mwait`.

Dependencies/integration: touches both FP vector scheduling and special side-effecting monitor/wait instructions. Memory variants rely on AGU/LSU/load accounting.

Observed model behavior: `addsub*` behave like ordinary vector arithmetic (`1` uOp, latency `3`, throughput `0.50`), while horizontal ops (`hadd*`, `hsub*`) are heavier at `3` uOps, latency `4`, throughput `2.00`. `lddqu` is a plain load-form move. `monitor` and `mwait` are modeled with the same `100` uOp / `100` latency / `25.00` throughput placeholder style seen elsewhere, with `mwait` additionally marked load+store.

Risks/study notes: combines normal SSE3 datapath checks with placeholder system-instruction checks, so failures can come from very different model changes. The file is a concise bridge between the huge SSE1/SSE2 suites and the special-instruction tests.

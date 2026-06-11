# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpopcntdqvl.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-avx512vpopcntdqvl.s`
Purpose: VL coverage for `vpopcntd/q` on XMM and YMM. Important symbols/config: XMM broadcasts `1to4`/`1to2`, YMM broadcasts `1to8`/`1to4`, plus `{k1}` and `{z}`; reg forms are all 1 uOp, 1-cycle, 0.50 throughput, with XMM memory latency 7 and YMM memory latency 8. Dependencies/integration: validates width-sensitive VL entries while keeping identical resource splits across `d` and `q` variants. Risks/study notes: this file is useful for distinguishing full-width vs VL scheduler behavior, since ZMM throughput is 1.00 in the sibling file but VL throughput is 0.50 here.

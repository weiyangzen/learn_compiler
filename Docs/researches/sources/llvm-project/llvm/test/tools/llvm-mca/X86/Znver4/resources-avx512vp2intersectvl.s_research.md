# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vp2intersectvl.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vp2intersectvl.s`
Purpose: VL companion test for `vp2intersectd/q` over `xmm` and `ymm`, again with plain memory and broadcast forms. Like the full-width file, it actually targets `-mcpu=tigerlake` and checks `ICXPort*` resource pressure, not Znver4 units. Key expectations: register forms are 1 uOp, latency 1, throughput 0.50; memory forms are 2 uOps with latency 7 for `xmm` and 8 for `ymm`, throughput 0.50 throughout. Integration role: validates that VL encodings have separate latency/throughput entries and dual-port usage on Intel’s model. Study note: the symmetric port-0/port-1 and port-2/port-3 pressure is the main modeled behavior here.

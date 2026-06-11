# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vp2intersect.s

Source group: `group-007179-7ac63387e1b1`
Grouped report: `Docs/researches/groups/group-007179-7ac63387e1b1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-avx512vp2intersect.s`
Purpose: regression for `vp2intersectd/q` full-width forms, including memory and broadcast memory operands. The notable configuration detail is that although the file lives under `Znver4`, the `RUN` line uses `-mcpu=tigerlake`, and the checked resources are Intel-style `ICXPort*`, not Znver4 units. Important expectations: register forms are 1 uOp, latency 1, throughput 1.00; memory and broadcast forms are 2 uOps, latency 8, throughput 1.00. Integration role: this is still an `llvm-mca` scheduler/resource test, but it is logically tied to Tiger Lake/Ice Lake port modeling rather than AMD. Risk: directory placement is misleading and could confuse future maintenance or bulk audits of Znver4 coverage.

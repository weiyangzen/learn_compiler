# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m85-mve-pred.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m85-mve-pred.s`
- Purpose: Cortex-M85 MVE predicate-path regression covering compare, tail-predicate, predicate setup, predicated execution, and predicate load/store instructions under `llvm-mca -instruction-tables`.
- Important visible coverage: `vcmp`/`vpt` variants across FP and integer element types, vector-vs-vector and vector-vs-scalar forms, `vctp.{8,16,32,64}`, `vpst`, `vorrt`, plus `vstr p0` and `vldr p0`. The source also records a known gap: `#vpnot FIXME: crashes compiler`.
- Integration/risk/study notes: the file ensures predicate-producing instructions are modeled and emitted correctly, including side-effect marking for `vpst`/`vpt*` and predicate memory ops. It is sensitive to canonicalization (`vorrt q0, q0, q0` is checked as `vmovt q0, q0`), to crash fixes around `vpnot`, and to predicate memory scheduling. Study-wise, most compares/tail-predicate ops are `1` uOp, latency `1`, throughput `2.00`; predicate load/store are the only visible memory users.

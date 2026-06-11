# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/rvv/strided-load-x0.s

Source group: `group-007078-ab26bed3e78e`
Grouped report: `Docs/researches/groups/group-007078-ab26bed3e78e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX390/rvv/strided-load-x0.s`
- Purpose: X390 RVV load-model test comparing strided loads (`vlse*`) against unit-stride loads (`vle*`), including the special source form where the stride register is `zero`.
- Important symbols/configuration: `RUN: llvm-mca -mtriple=riscv64 -mcpu=sifive-x390 -instruction-tables=full -iterations=1`; this file checks both the richer per-instruction table (`Bypass Latency`, resource acquire/release windows, LLVM opcode names) and the normal resource-pressure summary. It runs under two vector types: `e32,m1` and `e64,m1`.
- Visible dependency surface: X390-specific resource set is wider than X280 (`PipeAB`, `VA1`, `VA2`, `VCQ`, `VL`). The full instruction table exposes concrete opcode names like `VLSE8_V` and resource intervals such as `VL[1,33]`.
- Integration role: validates that `vlse*` is modeled as much more expensive than `vle*`, and that changing the active `SEW` from `e32` to `e64` reduces strided-load cost in the checked model (`35/32` down to `19/16`). The visible checks also show that `vlse*.v ..., zero` has the same modeled cost and resources as `vlse*.v ..., a2`; it is not treated like `vle*` here.
- Risks: this file couples tightly to scheduler internals because it checks opcode names and precise resource interval formatting, not just headline numbers. Any canonicalization of `vlse(..., zero)` or resource-table reshaping will break it.
- Study notes: this is the clearest file in the set for understanding `-instruction-tables=full`. The first `Resources:` block describes composite resources and acquire/release timing; the second shows the flattened pressure totals used by normal `llvm-mca` summaries.

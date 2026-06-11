# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti4-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti4-diagnostics.s`
Negative parser coverage for `luti4`, checking lane bounds for both one-register and two-register table-list forms, rejecting non-consecutive lists, and enforcing type consistency. The file documents the narrower lane ranges for `.b` (`0..1`) versus `.h` (`0..3`). Integration role is list-shape and width validation; risk is that list canonicalization changes can unintentionally relax or overconstrain accepted syntax.

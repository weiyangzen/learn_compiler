# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m85-mve-int.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m85-mve-int.s`
- Purpose: an auto-generated `llvm-mca` instruction-table regression for Cortex-M85 MVE integer/vector instructions. The `RUN` line fixes `thumbv8.1-m.main-none-none-eabi`, `-mcpu=cortex-m85`, `-mattr=+mve.fp`, and checks printed scheduling/resource data with `FileCheck`.
- Important visible coverage: a very broad sweep of MVE integer op families (`vab*`, `vadd*`, `vmax/min*`, `vmla/mls*`, `vmov*`, `vmul*`, saturating shifts/arithmetic, reductions, reverses, predicate-independent logical ops). Checks validate per-instruction uOps/latency/throughput, side-effect flags, resource names, total per-iteration pressure, and per-instruction pressure.
- Integration/risk/study notes: this file is tightly coupled to the M85 scheduling model and asm-printer canonicalization, so it is brittle to scheduler renames or alias changes. Visible patterns are useful: many simple vector ALU ops are `1` uOp with latency `1` or `2`; reductions/accumulations often have latency `4`; carry/borrow and `vshlc` are marked with unmodeled side effects; pressure is concentrated on `M85UnitSlot0`, VFP sub-units, and `M85UnitVPortH/L`, not memory units.

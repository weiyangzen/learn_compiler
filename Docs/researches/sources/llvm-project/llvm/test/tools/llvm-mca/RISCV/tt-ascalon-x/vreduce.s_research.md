# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vreduce.s

Source group: `group-007081-7bc3f879c44e`
Grouped report: `Docs/researches/groups/group-007081-7bc3f879c44e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/tt-ascalon-x/vreduce.s`
- Purpose: regression test for integer and floating-point vector reductions on Ascalon-X, covering sum/min/max and ordered vs unordered FP sum.
- Important symbols/config: grouped by “simple integer”, “advanced integer”, “simple floating point”, and “advanced floating point”; SEW/LMUL varied with `vsetvli ... tu, mu`.
- Dependencies: `llvm-mca`, `FileCheck`, Ascalon vector and FX resources.
- Integration role: checks that reductions scale with LMUL and that FP ordered-sum (`vfredosum.vs`) has a much larger modeled cost than unordered-sum or min/max.
- Risks: this is especially sensitive to scheduling-model retuning because the expected latencies are large and highly specific; the long file also makes manual review difficult.
- Study notes: integer reductions use `AscalonFX + AscalonV[n]` with roughly linear LMUL scaling. `vfredusum.vs` follows the same pattern, but `vfredosum.vs` explodes to `18/36/72/144` latency/resource holds, making it the standout “expensive” reduction in this model.

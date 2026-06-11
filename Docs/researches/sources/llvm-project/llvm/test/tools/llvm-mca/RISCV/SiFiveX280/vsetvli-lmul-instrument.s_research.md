# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetvli-lmul-instrument.s

Source group: `group-007078-ab26bed3e78e`
Grouped report: `Docs/researches/groups/group-007078-ab26bed3e78e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetvli-lmul-instrument.s`
- Purpose: register-AVL counterpart to the `vsetivli` LMUL test, verifying that plain `vsetvli` also drives later instruction costing.
- Important symbols/configuration: uses `vsetvli zero, a0, ...` instead of an immediate AVL, still under `-timeline -iterations=1`.
- Visible dependency surface: identical X280 resource classes to the immediate form.
- Integration role: the checked behavior mirrors the immediate test: `vadd.vv` at `m1` has throughput `2.00`, and at `m8` it has `16.00`. This isolates the scheduling dependency on the resulting `vtype`, not the AVL encoding form.
- Risks: if `vsetvli` and `vsetivli` ever diverge in modeling, this file should catch it; until then it is intentionally redundant coverage.
- Study notes: compare with the immediate-form file to see that visible costs are the same here even though the control instruction encoding differs.

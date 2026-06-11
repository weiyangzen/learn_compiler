# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetivli-lmul-instrument.s

Source group: `group-007078-ab26bed3e78e`
Grouped report: `Docs/researches/groups/group-007078-ab26bed3e78e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/vsetivli-lmul-instrument.s`
- Purpose: focused instrumentation test proving `llvm-mca` honors `vsetivli` state when modeling a following vector op.
- Important symbols/configuration: `-timeline -iterations=1`; sequence is `vsetivli ... e8, m1` + `vadd.vv`, then `vsetivli ... e8, m8` + `vadd.vv`.
- Visible dependency surface: X280 `PipeA`, `VA`, and `VCQ` resources; `vsetivli` is checked as side-effecting with 3-cycle latency.
- Integration role: the only changing variable is `LMUL`, and the checked `vadd.vv` cost jumps from throughput `2.00` to `16.00` with corresponding `VA` pressure `3.00` to `17.00`. That makes this a precise regression for vtype-sensitive scheduling.
- Risks: small file, but intentionally sensitive to any change in how `llvm-mca` carries `vsetivli` state into later instruction lookup.
- Study notes: the timeline view is short and fully visible, so it is a useful minimal example of how these tests encode execution/retire ordering.

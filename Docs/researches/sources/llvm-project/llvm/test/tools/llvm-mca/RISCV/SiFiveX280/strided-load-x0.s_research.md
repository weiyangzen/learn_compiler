# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/strided-load-x0.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/strided-load-x0.s`
- Purpose: compares strided loads with arbitrary stride register vs `x0` stride and against unit-stride `vle*`, under two SEWs.
- Important symbols/config: `vlse*.v` with `a2` and `zero`, then `vle*`; at `e32,m1` strided loads cost `19/16` while `vle*` are much cheaper; at `e64,m1` strided loads drop to `11/8`.
- Dependencies/integration: vector load scheduling plus operand-special-case handling; backend currently models `x0` stride the same as nonzero stride.
- Risks/study notes: key takeaway is `vlse(..., zero)` is not folded to `vle` in the performance model; if that changes, this file should catch it.

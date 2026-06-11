# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/reduction.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/reduction.s`
- Purpose: reduction-operation input suite for integer and floating-point reductions, including widening reductions.
- Important symbols/config: integer reductions include `vredand`, `vredor`, `vredxor`, `vredsum`, `vredmin*`, `vredmax*`; widening integer reductions include `vwredsum*`; FP reductions include `vfredmax`, `vfredmin`, `vfredosum`, `vfredusum`, `vfwredosum`, `vfwredusum`.
- Dependencies/integration: uses scalar seed/result lane convention through `.vs` forms with vector regs `v8`, `v16`, `v24`; contributes horizontal-operation coverage, which is distinct from the mostly lane-wise files above.
- Risks/study notes: reductions have different semantic structure from ordinary vector ops even though syntax stays simple; FP reductions begin only at `e16`, matching visible FP element support; because no masks appear, masked-reduction behavior is not covered here.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/arithmetic.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/arithmetic.s`
- Purpose: very large RVV arithmetic fixture spanning basic add/sub, carry/borrow families, widening add/sub, averaging, saturating, reverse-subtract, and related widened-source forms.
- Important symbols/configuration: almost every block follows `vsetvli x28, x0, e*, m*, tu, mu`, then emits one op over `vv`, `vx`, `vi`, masked `vvm/vxm/vim`, or widened `wv/wx` forms; common registers are `v8`, `v16`, `v24`, scalar `x30`, and mask `v0`.
- Dependencies and integration: depends on RVV assembler legality for each `SEW/LMUL` tuple; this is clearly a reusable input matrix for downstream RVV tests rather than a checked performance file.
- Risks and study notes: the combinatorial duplication is the main maintenance risk, but it also reveals legality boundaries because widened ops stop before illegal `LMUL/SEW` combinations. The consistent `tu, mu` policy means these samples preserve tail and mask state, which matters if reused in semantic or scheduler tests.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlse-vsse.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vlse-vsse.s`
- Purpose: strided vector memory input suite for loads and stores.
- Important symbols/config: uses `vsetvli zero, zero, ..., ta, ma`; covers `vlse{8,16,32,64}.v` and `vsse{8,16,32,64}.v` with stride operand `t0`.
- Dependencies/integration: depends on base `a0` plus scalar stride `t0`; this isolates strided-memory forms from the unit-stride and segmented-memory files.
- Risks/study notes: coverage is intentionally narrow, with no fault-only-first or mask variants visible; because only one stride register is used and no negative/zero stride examples are present, operand-value corner cases are outside scope.

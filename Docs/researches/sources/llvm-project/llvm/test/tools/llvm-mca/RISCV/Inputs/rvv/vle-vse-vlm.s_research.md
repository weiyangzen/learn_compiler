# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vle-vse-vlm.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/vle-vse-vlm.s`
- Purpose: unit-stride memory input suite covering basic vector loads/stores, mask loads/stores, and fault-only-first loads.
- Important symbols/config: unlike many arithmetic files, this one uses `vsetvli zero, zero, ..., ta, ma`; covers `vle{8,16,32,64}.v`, `vse{8,16,32,64}.v`, `vlm.v`, `vsm.v`, and `vle{8,16,32,64}ff.v`.
- Dependencies/integration: depends on base address register `a0`; the policy bits switch to tail/mask agnostic, which is notable for memory examples; it supplies baseline load/store opcode coverage for RVV memory-path modeling.
- Risks/study notes: the top comment has a visible typo (`unit-strde`); using `zero, zero` instead of a named temp register makes the file more purely declarative but may hide that `vl` is discarded; fault-only-first coverage is present only for loads, consistent with visible opcode set.

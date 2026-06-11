# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/shift.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/shift.s`
Purpose: broad shift/narrow-shift coverage for logical, arithmetic, narrowing, and scaled/saturating shifts: `vsll`, `vsrl`, `vsra`, `vnsr{l,a}`, and `vssr{l,a}`. Important symbols include `.vv/.vx/.vi` and `.wv/.wx/.wi` forms plus a self-destination case `vnsrl.wv v4, v4, v20, v0.t`. Integration role: verifies one of the larger opcode clusters in RVV and captures the distinction between plain, narrowing, and scaling shifts. Study note: this file is a strong reference for immediate-5-bit upper bounds via repeated `31` cases.

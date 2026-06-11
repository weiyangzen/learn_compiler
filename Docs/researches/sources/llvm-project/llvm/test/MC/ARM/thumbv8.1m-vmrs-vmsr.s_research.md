# Research: sources/llvm-project/llvm/test/MC/ARM/thumbv8.1m-vmrs-vmsr.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumbv8.1m-vmrs-vmsr.s`
Purpose: encodes new ARMv8.1-M `vmrs`/`vmsr` system registers spanning FP status (`fpscr_nzcvqc`), security-extension registers (`fpcxtns`, `fpcxts`), and MVE registers (`vpr`, `p0`) under different feature combinations. Important dependencies are `+8msecext`, `+mve`, and `+vfp2` toggles. Study note: this file is a dense feature-matrix contract for matcher predicates.

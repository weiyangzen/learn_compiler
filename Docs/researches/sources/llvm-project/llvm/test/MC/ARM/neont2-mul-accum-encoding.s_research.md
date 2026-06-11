# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-mul-accum-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-mul-accum-encoding.s`
Thumb-2 multiply-accumulate family test for `vmla`/`vmls`, long forms `vmlal`/`vmlsl`, saturating doubling forms `vqdmlal`/`vqdmlsl`, and scalar-lane multiply operands. Important visible details are long destination widening, signed vs unsigned long ops, float vs integer MAC, and lane-indexed scalar source syntax. This file integrates multiple multiply pipelines and is useful for studying the scalar-lane encoding subcases that often regress separately.

# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-ldr.w-str.w.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-ldr.w-str.w.s`
Purpose: exhaustive validation of Thumb2 pre/post-indexed `ldr/str` forms, covering invalid operands, `.w` suffix equivalence, condition codes, `sp`/`pc` cases, and immediate ranges. Important themes are writeback hazards (`Rt == Rn`), allowed offset range `[-255,255]`, and exact encoding parity between suffixed/unsuffixed spellings. Risk: large diagnostic surface and some `TODO` comments indicate intentional divergence from GAS warnings.

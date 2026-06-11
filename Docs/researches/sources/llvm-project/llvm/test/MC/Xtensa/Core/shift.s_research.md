# Research: sources/llvm-project/llvm/test/MC/Xtensa/Core/shift.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/Core/shift.s`
This file covers Xtensa shift/extract instructions: `extui`, `sll/slli`, `sra/srai`, `src`, `srl/srli`, and shift-state controls `ssa8l`, `ssai`, `ssl`, `ssr`. It spans several immediate-domain rules and both data and shift-state instructions. Integration role: encoder coverage for shift formats and shift-state side instructions. Risk is mostly in immediate field packing, especially the split semantics of `extui`.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d-sve-only.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1d-sve-only.s`
Positive SVE-only coverage for `st1d` forms not legal in streaming mode; it focuses on scalar+vector addressing with `uxtw/sxtw/lsl #3` and vector-base addressing. Integration role is identical to `st1b-sve-only.s`: feature-gate separation for streaming mode.
